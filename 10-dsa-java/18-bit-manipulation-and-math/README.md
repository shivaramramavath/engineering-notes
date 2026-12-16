# Module 18: Bit Manipulation & Math

> Master two's complement bit tricks, Java `Integer`/`Long` bit intrinsics, XOR cancellation and prefix parity, bitmask subset enumeration and DP, Euclidean/Extended GCD, modular arithmetic, prime sieves, fast exponentiation, combinatorics, geometry, randomisation, and impartial game theory.

| Attribute | Value |
| :--- | :--- |
| **Module** | `18-bit-manipulation-and-math` |
| **Level** | Beginner to Hard |
| **Prerequisites** | [Module 01: Java Toolbox](../01-java-toolbox/README.md), [Module 03: Complexity & Analysis](../03-complexity-and-analysis/README.md), [Module 05: Hashing](../05-hashing/README.md) |
| **Notes** | 12 core notes (`00`–`11`) + verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Active (Part 1 `00`–`05` Complete) |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [Bit Tricks & Java Bit Methods](./00-bit-tricks-and-java-bit-methods.md) | Two's complement, `n & (n - 1)`, `n & -n`, `>>` vs `>>>`, `Integer`/`Long` intrinsics, Gosper's hack | P1–P5 (Easy -> Hard) |
| `01` | [XOR Patterns & Single Number](./01-xor-patterns-and-single-number.md) | Self-inverse cancellation, index-value pairing, differentiating bit split, mod-3 bit counter, prefix XOR | P1–P5 (Easy -> Hard) |
| `02` | [Subsets with Bitmask](./02-subsets-with-bitmask.md) | Power set `[0, 1 << n)`, bit-by-bit construction, bitmask DP, Meet-in-the-Middle for $n \le 40$ | P1–P5 (Easy -> Hard) |
| `03` | [Counting Bits & Masks](./03-counting-bits-and-masks.md) | Popcount DP, 26-bit character masks, bit-position Hamming contribution, vowel parity masks, submask enumeration | P1–P5 (Easy -> Hard) |
| `04` | [GCD, LCM & Modular Arithmetic](./04-gcd-lcm-and-modular-arithmetic.md) | Euclidean GCD, overflow-safe LCM, Bézout's identity, Extended GCD modular inverse, subarray GCD compression | P1–P5 (Easy -> Hard) |
| `05` | [Sieve & Prime Factorisation](./05-sieve-and-prime-factorisation.md) | Sieve of Eratosthenes, $O(\sqrt{n})$ trial division, SPF sieve, prime-factor DSU, segmented sieve | P1–P5 (Easy -> Hard) |
| `06` | [Fast Exponentiation & Matrix Power](./06-fast-exponentiation-and-matrix-power.md) | Binary exponentiation ($a^b \bmod m$), Fermat's inverse, $k \times k$ matrix exponentiation for linear recurrences | P1–P5 (Easy -> Hard) |
| `07` | [Combinatorics & nCr mod P](./07-combinatorics-and-ncr-mod-p.md) | Factorial + inverse factorial precomputation, Pascal's triangle, Lucas' theorem, Catalan numbers, stars and bars | P1–P5 (Easy -> Hard) |
| `08` | [Number Theory Problems](./08-number-theory-problems.md) | Euler's totient $\varphi(n)$, Chinese Remainder Theorem, inclusion-exclusion, floor division blocks | P1–P5 (Easy -> Hard) |
| `09` | [Geometry Basics](./09-geometry-basics.md) | Cross/dot products, orientation tests, convex hull (Andrew's monotone chain), line intersection, polygon area | P1–P5 (Easy -> Hard) |
| `10` | [Randomisation & Reservoir Sampling](./10-randomisation-and-reservoir-sampling.md) | Fisher–Yates shuffle, Reservoir Sampling ($k=1$ and $k$), weighted prefix-sum sampling, Las Vegas vs Monte Carlo | P1–P5 (Easy -> Hard) |
| `11` | [Game Theory Basics](./11-game-theory-basics.md) | Winning/losing states, Nim-sum XOR invariant, Sprague–Grundy theorem, MEX computation | P1–P5 (Easy -> Hard) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Power of 2/4, lowest set bit, range AND, arithmetic without `+`/`*`/`/` | Bitwise identities & `Integer` intrinsics | [`00`](./00-bit-tricks-and-java-bit-methods.md) |
| Every element repeats $2\times$ or $3\times$ except 1 or 2; subarray XOR = $k$ | XOR cancellation / bit split / prefix XOR | [`01`](./01-xor-patterns-and-single-number.md) |
| Small $n \le 20$ (or $n \le 40$), subsets, $k$-partition, closest sum | Bitmask enumeration / Bitmask DP / MitM | [`02`](./02-subsets-with-bitmask.md) |
| Alphabet $\le 26$ disjointness, even/odd character parity, puzzle submasks | Character bitmasks & submask loops | [`03`](./03-counting-bits-and-masks.md) |
| Divisibility, water jugs, $ax \equiv 1 \pmod m$, subarray GCD = $k$ | Euclidean / Extended GCD & modular math | [`04`](./04-gcd-lcm-and-modular-arithmetic.md) |
| Primes up to $N$, fast factorisation for $Q$ queries, primes in $[L, R]$ | Sieve, SPF table & segmented sieve | [`05`](./05-sieve-and-prime-factorisation.md) |
| Huge exponent $b \le 10^{18}$, $n$-th term of linear recurrence | Binary & matrix exponentiation | [`06`](./06-fast-exponentiation-and-matrix-power.md) |
| Count arrangements/paths modulo $10^9+7$ | Factorial inverses & combinatorics | [`07`](./07-combinatorics-and-ncr-mod-p.md) |
| Coprime counts, simultaneous congruences, union of divisibility sets | Totient, CRT & inclusion-exclusion | [`08`](./08-number-theory-problems.md) |
| Collinear points, polygon area, minimum enclosing fence | Cross product & convex hull | [`09`](./09-geometry-basics.md) |
| Uniform stream sample, unbiased shuffle, weighted pick | Reservoir sampling & Fisher–Yates | [`10`](./10-randomisation-and-reservoir-sampling.md) |
| Two-player optimal play, pile-removal games | Nim-sum & Grundy MEX | [`11`](./11-game-theory-basics.md) |

---

## Practice Problems Index (`00`–`05`)

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| 00.1 | Minimum Bit Flips to Convert Number | `Easy` | XOR & Popcount | [`00`](./00-bit-tricks-and-java-bit-methods.md#problem-1-minimum-bit-flips-to-convert-number-easy--pattern-xor--popcount) |
| 00.2 | Power of Four Validator | `Easy` | Bitwise Clearing & Power Check | [`00`](./00-bit-tricks-and-java-bit-methods.md#problem-2-power-of-four-validator-easy--pattern-bitwise-clearing--power-check) |
| 00.3 | Bitwise AND of Inclusive Range | `Medium` | Bitwise Range AND | [`00`](./00-bit-tricks-and-java-bit-methods.md#problem-3-bitwise-and-of-inclusive-range-medium--pattern-bitwise-range-and) |
| 00.4 | Integer Quotient Without Multiplication or Division | `Medium` | Bitwise Binary Division | [`00`](./00-bit-tricks-and-java-bit-methods.md#problem-4-integer-quotient-without-multiplication-or-division-medium--pattern-bitwise-binary-division) |
| 00.5 | Next Larger Integer with Identical Popcount | `Hard` | Gosper's Hack | [`00`](./00-bit-tricks-and-java-bit-methods.md#problem-5-next-larger-integer-with-identical-popcount-hard--pattern-gospers-hack) |
| 01.1 | Unique Element Among Pairs | `Easy` | XOR Cancellation | [`01`](./01-xor-patterns-and-single-number.md#problem-1-unique-element-among-pairs-easy--pattern-xor-cancellation) |
| 01.2 | Missing Number in `0..n` Range | `Easy` | Index-Value XOR Pairing | [`01`](./01-xor-patterns-and-single-number.md#problem-2-missing-number-in-0n-range-easy--pattern-index-value-xor-pairing) |
| 01.3 | Two Unique Elements Among Pairs | `Medium` | Differentiating Bit Partition | [`01`](./01-xor-patterns-and-single-number.md#problem-3-two-unique-elements-among-pairs-medium--pattern-differentiating-bit-partition) |
| 01.4 | Unique Element Among Triples | `Medium` | Bitwise Mod-3 Counter | [`01`](./01-xor-patterns-and-single-number.md#problem-4-unique-element-among-triples-medium--pattern-bitwise-mod-3-counter) |
| 01.5 | Count Subarrays with Given XOR Target | `Hard` | Prefix XOR & Subarray Counting | [`01`](./01-xor-patterns-and-single-number.md#problem-5-count-subarrays-with-given-xor-target-hard--pattern-prefix-xor--subarray-counting) |
| 02.1 | Enumerate All Subsets via Bitmask | `Easy` | Bitmask Power Set | [`02`](./02-subsets-with-bitmask.md#problem-1-enumerate-all-subsets-via-bitmask-easy--pattern-bitmask-power-set) |
| 02.2 | Subset Sum Feasibility via Bitmask | `Easy` | Bitmask Subset Sum | [`02`](./02-subsets-with-bitmask.md#problem-2-subset-sum-feasibility-via-bitmask-easy--pattern-bitmask-subset-sum) |
| 02.3 | Count Subsets with Maximum Bitwise OR | `Medium` | Incremental Bitmask OR | [`02`](./02-subsets-with-bitmask.md#problem-3-count-subsets-with-maximum-bitwise-or-medium--pattern-incremental-bitmask-or) |
| 02.4 | Partition Array into $k$ Equal-Sum Subsets | `Medium` | Bitmask DP | [`02`](./02-subsets-with-bitmask.md#problem-4-partition-array-into-k-equal-sum-subsets-medium--pattern-bitmask-dp) |
| 02.5 | Closest Subsequence Sum | `Hard` | Meet-in-the-Middle with Bitmask | [`02`](./02-subsets-with-bitmask.md#problem-5-closest-subsequence-sum-hard--pattern-meet-in-the-middle-with-bitmask) |
| 03.1 | Popcount Array from `0` to `n` | `Easy` | DP Popcount Recurrence | [`03`](./03-counting-bits-and-masks.md#problem-1-popcount-array-from-0-to-n-easy--pattern-dp-popcount-recurrence) |
| 03.2 | Maximum Product of Word Lengths Without Shared Letters | `Easy` | 26-Bit Character Mask | [`03`](./03-counting-bits-and-masks.md#problem-2-maximum-product-of-word-lengths-without-shared-letters-easy--pattern-26-bit-character-mask) |
| 03.3 | Total Pairwise Hamming Distance | `Medium` | Bit-Position Contribution | [`03`](./03-counting-bits-and-masks.md#problem-3-total-pairwise-hamming-distance-medium--pattern-bit-position-contribution) |
| 03.4 | Longest Substring with Even Counts of Target Vowels | `Medium` | Prefix Parity Bitmask | [`03`](./03-counting-bits-and-masks.md#problem-4-longest-substring-with-even-counts-of-target-vowels-medium--pattern-prefix-parity-bitmask) |
| 03.5 | Count Valid Words Matching Puzzle Masks | `Hard` | Submask Enumeration | [`03`](./03-counting-bits-and-masks.md#problem-5-count-valid-words-matching-puzzle-masks-hard--pattern-submask-enumeration) |
| 04.1 | Greatest Common Divisor of Array Min and Max | `Easy` | Euclidean GCD | [`04`](./04-gcd-lcm-and-modular-arithmetic.md#problem-1-greatest-common-divisor-of-array-min-and-max-easy--pattern-euclidean-gcd) |
| 04.2 | Overflow-Safe LCM of Two Integers | `Easy` | Overflow-Safe LCM | [`04`](./04-gcd-lcm-and-modular-arithmetic.md#problem-2-overflow-safe-lcm-of-two-integers-easy--pattern-overflow-safe-lcm) |
| 04.3 | Water Jug Reachability Check | `Medium` | Bézout's Identity | [`04`](./04-gcd-lcm-and-modular-arithmetic.md#problem-3-water-jug-reachability-check-medium--pattern-bézouts-identity) |
| 04.4 | Modular Multiplicative Inverse via Extended GCD | `Medium` | Extended Euclidean Algorithm | [`04`](./04-gcd-lcm-and-modular-arithmetic.md#problem-4-modular-multiplicative-inverse-via-extended-gcd-medium--pattern-extended-euclidean-algorithm) |
| 04.5 | Count Subarrays with GCD Equal to $k$ | `Hard` | Compressed Subarray GCD | [`04`](./04-gcd-lcm-and-modular-arithmetic.md#problem-5-count-subarrays-with-gcd-equal-to-k-hard--pattern-compressed-subarray-gcd) |
| 05.1 | Count Primes Strictly Less Than `n` | `Easy` | Sieve of Eratosthenes | [`05`](./05-sieve-and-prime-factorisation.md#problem-1-count-primes-strictly-less-than-n-easy--pattern-sieve-of-eratosthenes) |
| 05.2 | Distinct Prime Factors of an Integer | `Easy` | Trial Division Factorisation | [`05`](./05-sieve-and-prime-factorisation.md#problem-2-distinct-prime-factors-of-an-integer-easy--pattern-trial-division-factorisation) |
| 05.3 | Divisor Count via Smallest Prime Factor | `Medium` | SPF Sieve Factorisation | [`05`](./05-sieve-and-prime-factorisation.md#problem-3-divisor-count-via-smallest-prime-factor-medium--pattern-spf-sieve-factorisation) |
| 05.4 | Largest Component Size by Common Prime Factor | `Medium` | Prime Factorisation + DSU | [`05`](./05-sieve-and-prime-factorisation.md#problem-4-largest-component-size-by-common-prime-factor-medium--pattern-prime-factorisation--dsu) |
| 05.5 | Count Primes in Large Range `[L, R]` | `Hard` | Segmented Sieve | [`05`](./05-sieve-and-prime-factorisation.md#problem-5-count-primes-in-large-range-l-r-hard--pattern-segmented-sieve) |

---

**Navigation:** [<- Previous Module](../17-greedy-and-divide-and-conquer/README.md) | [Course Index](../README.md) | [Start Note 00 ->](./00-bit-tricks-and-java-bit-methods.md)
