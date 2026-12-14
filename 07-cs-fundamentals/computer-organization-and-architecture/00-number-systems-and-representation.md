# Number Systems and Data Representation

> **Summary:** Digital computers represent all integers, real numbers, and characters as fixed-width binary patterns using positional base-2 encoding, two's complement for signed integers, and IEEE 754 for floating-point values.

| Attribute | Details |
| :--- | :--- |
| **Subject** | COA |
| **Level** | Beginner |
| **Prerequisites** | None (module entry point) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
Number systems and data representation define how physical voltage levels (high/low) inside a processor are interpreted as mathematical values:
- **Positional bases:** Binary (base-2), Octal (base-8), Decimal (base-10), and Hexadecimal (base-16).
- **Signed integer encodings:** Sign-magnitude, 1's complement, and **two's complement** (the universal standard in modern CPUs).
- **Floating-point encoding:** **IEEE 754** standard, which splits a fixed-width word into sign ($S$), biased exponent ($E$), and significand/mantissa ($M$).

## 2. Why It Exists
Transistors operate reliably as two-state switches (ON/OFF, high/low voltage) rather than 10-state analog devices, which are sensitive to noise and voltage drift. Because hardware registers have a fixed bit width ($8, 16, 32, 64$ bits), computer architects needed standardized encodings to:
1. Perform addition and subtraction with a single unified adder circuit (achieved by two's complement).
2. Represent both astronomically large and microscopically small real numbers within 32 or 64 bits (achieved by IEEE 754).
3. Compactly display long bit strings to humans (achieved by hexadecimal, where 1 hex digit = 4 bits).

## 3. Intuition & Analogy
- **Two's complement as a car odometer:** Imagine a 3-digit decimal odometer at `000`. Moving forward gives `001, 002, ...`. Turning it backward by 1 mile wraps around to `999` (representing `-1`), `998` (`-2`), and so on. Notice that `999 + 002 = 1001`, and dropping the carry-out leaves `001` ($-1 + 2 = +1$). Two's complement is simply a binary odometer where the most significant bit has negative weight ($-2^{n-1}$).
- **IEEE 754 as scientific notation:** Instead of writing `0.000000000000000314` or `31400000000000000`, scientists write $3.14 \times 10^{-16}$. IEEE 754 does the exact same thing in base 2: $(-1)^S \times (1.M)_2 \times 2^{E - \text{bias}}$.

## 4. How It Works
```mermaid
flowchart LR
    A["32-bit IEEE 754 Word"] --> B["Bit 31: Sign S (1 bit)"]
    A --> C["Bits 30..23: Biased Exponent E (8 bits, bias = 127)"]
    A --> D["Bits 22..0: Fraction / Mantissa M (23 bits)"]
    B --> E["Value = (-1)^S * (1 + M) * 2^(E - 127)"]
    C --> E
    D --> E
```

1. **Two's Complement ($n$-bit):**
   - Range: $[-2^{n-1},\; 2^{n-1} - 1]$.
   - Negation rule: Invert all bits and add $1$ ($\sim x + 1$).
   - **Overflow rule (signed):** Occurs if and only if adding two positives yields a negative, or adding two negatives yields a positive (equivalently, carry-in to the MSB $\neq$ carry-out of the MSB).
2. **IEEE 754 Single Precision (32-bit) & Double Precision (64-bit):**
   - **Normalized numbers ($0 < E < 2^k - 1$):** Implicit leading `1.` before the fraction bits.
   - **Subnormal / Denormalized ($E = 0, M \neq 0$):** Implicit leading `0.` with exponent $1 - \text{bias}$, enabling gradual underflow near zero.
   - **Zero ($E = 0, M = 0$):** $+0.0$ and $-0.0$ depending on $S$.
   - **Infinity ($E = \text{all } 1\text{s}, M = 0$):** $+\infty$ or $-\infty$.
   - **NaN ($E = \text{all } 1\text{s}, M \neq 0$):** Not a Number (e.g., $0/0$ or $\sqrt{-1}$).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **LSB / MSB** | Least Significant Bit (rightmost, weight $2^0$) / Most Significant Bit (leftmost). |
| **Two's Complement** | Signed integer encoding where the MSB has weight $-2^{n-1}$, yielding a single zero and unified add/sub hardware. |
| **Signed Overflow** | Condition where the true arithmetic sum exceeds $[-2^{n-1}, 2^{n-1}-1]$; detected when $C_{\text{in, MSB}} \oplus C_{\text{out, MSB}} = 1$. |
| **Endianness** | Byte ordering in memory: **Little-endian** stores the LSB at the lowest address (x86-64); **Big-endian** stores the MSB first (network byte order). |
| **Bias (IEEE 754)** | Constant added to the true exponent so exponents are stored as unsigned integers ($127$ for 32-bit, $1023$ for 64-bit). |
| **Subnormal Number** | Floating-point value with $E = 0$ and $M \neq 0$ that sacrifices precision to represent values closer to zero without an abrupt gap. |
| **NaN (Not a Number)** | Special IEEE 754 encoding ($E = \text{all } 1\text{s}, M \neq 0$) representing undefined operations. |

## 6. Worked Example / Numerical

### Example A: 8-bit Two's Complement for $-45$
1. Write $+45$ in 8-bit binary: $45 = 32 + 8 + 4 + 1 = \texttt{00101101}_2$.
2. Invert all bits (1's complement): $\texttt{11010010}_2$.
3. Add $1$: $\texttt{11010010} + 1 = \texttt{11010011}_2$.
4. Check via MSB weight: $-128 + 64 + 16 + 2 + 1 = -45$.

### Example B: IEEE 754 Single Precision (32-bit) for $-13.625$
1. **Sign bit ($S$):** Negative $\implies S = 1$.
2. **Convert magnitude to binary:**
   - Integer part: $13 = \texttt{1101}_2$.
   - Fractional part: $0.625 = 0.5 + 0.125 = \texttt{0.101}_2$.
   - Combined: $13.625 = \texttt{1101.101}_2$.
3. **Normalize:** $\texttt{1101.101}_2 = \texttt{1.101101}_2 \times 2^3$.
4. **Biased Exponent ($E$):** $\text{true exp} + \text{bias} = 3 + 127 = 130 = \texttt{10000010}_2$.
5. **Mantissa ($M$, 23 bits):** Drop the implicit `1.`, pad trailing zeros:
   - $\texttt{10110100000000000000000}_2$.
6. **Final 32-bit IEEE 754 representation:**
   - Binary: `1 | 10000010 | 10110100000000000000000`
   - Hexadecimal: `0xC15A0000`

## 7. Advantages, Disadvantages & Trade-Offs
- **Two's Complement:**
  - *Pros:* Single representation of zero; addition and subtraction use the exact same binary adder; hardware sign extension is trivial (replicate MSB).
  - *Cons:* Asymmetric range (one extra negative number, $-2^{n-1}$, whose negation overflows).
- **IEEE 754 Floating Point:**
  - *Pros:* Huge dynamic range ($\approx \pm 3.4 \times 10^{38}$ in 32-bit); standardized rounding modes and exception handling (`Inf`, `NaN`) across hardware vendors.
  - *Cons:* Not associative ($(a + b) + c \neq a + (b + c)$ due to rounding); cannot represent decimal fractions like $0.1$ exactly in binary; higher hardware latency and area than integer ALU operations.

## 8. Comparison Table
| Representation (8-bit / 32-bit) | Zero Encoding(s) | Range (8-bit integer) | Negation Hardware | Primary Use |
| :--- | :--- | :--- | :--- | :--- |
| **Unsigned** | `00000000` (1) | $[0, 255]$ | N/A | Array indices, sizes, addresses |
| **Sign-Magnitude** | `+0` and `-0` (2) | $[-127, +127]$ | Flip MSB | Rarely used for integers; used for IEEE 754 mantissa sign |
| **1's Complement** | `+0` and `-0` (2) | $[-127, +127]$ | Bitwise NOT | Legacy systems, IP checksums |
| **Two's Complement** | `00000000` (1) | $[-128, +127]$ | Bitwise NOT + 1 | All modern CPU signed integer arithmetic |
| **IEEE 754 Float (32-bit)** | `+0.0` and `-0.0` (2) | $\approx \pm 3.4 \times 10^{38}$ | Flip sign bit $S$ | Scientific computing, graphics, ML |

## 9. Real-World Usage
- **CPU ALUs & Compilers:** Every `int32_t` / `int64_t` in C/C++, Rust, and Java uses two's complement; `float` / `double` follow IEEE 754 `binary32` / `binary64`.
- **Financial Systems:** Never use IEEE 754 `float`/`double` for currency because `0.1 + 0.2 != 0.3` in binary floating point; instead use fixed-point integers (cents) or decimal types (`DECIMAL`, IEEE 754-2008 `decimal64`).
- **Network Protocols & File Formats:** TCP/IP headers use **big-endian** ("network byte order"), while x86-64 CPUs use **little-endian**, requiring `htons()` / `ntohl()` conversions.

## 10. Common Misconceptions
1. **"Floating-point numbers are exact real numbers."** False. Only dyadic rationals ($k / 2^m$) with bounded precision are exact; `0.1` is a repeating binary fraction (`0.0001100110011...`).
2. **"Carry-out means overflow in two's complement."** False. Carry-out indicates **unsigned** overflow; **signed** overflow occurs when $C_{\text{in, MSB}} \neq C_{\text{out, MSB}}$. For example, `-1 + 1 = 0` produces a carry-out of `1`, yet there is no signed overflow.
3. **"Negating the minimum two's complement number gives its positive counterpart."** False. In 8-bit, `-(-128)` wraps back to `-128` because `+128` cannot be represented.

## 11. Quick Revision
- Hexadecimal groups 4 bits per digit (`0`–`F`), making memory addresses and bitmasks readable.
- Two's complement range for $n$ bits is $[-2^{n-1}, 2^{n-1}-1]$; negate by `~x + 1`.
- Sign extension preserves value when widening a signed integer by copying the MSB into all new upper bits.
- IEEE 754 `binary32`: 1 sign bit, 8 exponent bits (bias 127), 23 mantissa bits (24 bits of precision with implicit `1.`).
- IEEE 754 `binary64`: 1 sign bit, 11 exponent bits (bias 1023), 52 mantissa bits.
- `NaN != NaN` is always `true` in IEEE 754; use `isnan()` to test for `NaN`.
- **1-Minute Spoken Interview Answer:** "Modern CPUs represent signed integers in two's complement because it gives a single encoding for zero and lets the same adder circuit handle both addition and subtraction—the MSB simply carries negative weight $-2^{n-1}$. For real numbers, hardware implements IEEE 754 floating point, which splits bits into sign, biased exponent, and normalized mantissa with an implicit leading 1. Because binary floats cannot represent fractions like 0.1 exactly and rounding breaks associativity, we use integers or decimal types for financial math."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why does modern hardware use two's complement instead of sign-magnitude or 1's complement?</summary>

- **Concise Answer:** Two's complement provides a unique representation for zero and allows addition and subtraction to share the exact same binary adder without checking signs first.
- **Go Deeper:** In sign-magnitude, `00000000` (`+0`) and `10000000` (`-0`) both exist, complicating equality checks, and adding a positive and negative number requires comparing magnitudes and subtracting. Two's complement eliminates `-0` and turns subtraction `A - B` into `A + (~B + 1)`.
- **Likely Follow-Up:** What is the one edge case of two's complement? *Answer:* Asymmetric range—the most negative value ($-2^{n-1}$) has no positive counterpart, so negating it causes overflow.
- **Common Trap:** Saying two's complement is used "because it saves a bit." It still uses 1 bit for the sign (the MSB), just with negative positional weight.
</details>

<details>
<summary>2. [Basic] How do you detect signed overflow vs. unsigned overflow in an adder?</summary>

- **Concise Answer:** Unsigned overflow occurs when there is a carry-out (`C_out = 1`) from the MSB. Signed overflow occurs when the carry-in to the MSB differs from the carry-out of the MSB (`C_in_MSB XOR C_out_MSB = 1`).
- **Go Deeper:** Equivalently, signed overflow happens only when adding two numbers of the same sign produces a result with the opposite sign (e.g., `pos + pos = neg`). Adding a positive and a negative number can never cause signed overflow.
- **Likely Follow-Up:** Which CPU flags in x86 correspond to these? *Answer:* `CF` (Carry Flag) for unsigned overflow, and `OF` (Overflow Flag) for signed overflow.
- **Common Trap:** Checking `CF` for signed arithmetic—for example, `(-1) + 2 = 1` sets `CF = 1`, which is completely valid in signed arithmetic.
</details>

<details>
<summary>3. [Basic] What is the difference between little-endian and big-endian?</summary>

- **Concise Answer:** Little-endian stores the least significant byte at the lowest memory address, while big-endian stores the most significant byte at the lowest memory address.
- **Go Deeper:** For the 32-bit hex value `0x12345678` at address `0x100`: little-endian stores `78 56 34 12`, whereas big-endian stores `12 34 56 78`. x86-64 is little-endian; network protocols (IP/TCP) are big-endian.
- **Likely Follow-Up:** Does endianness affect bit order inside a byte or values inside CPU registers? *Answer:* No, endianness only defines byte ordering in byte-addressable memory.
- **Common Trap:** Reversing the nibbles inside each byte (`87 65 43 21`) instead of reversing whole bytes (`78 56 34 12`).
</details>

<details>
<summary>4. [Intermediate] Why is `0.1 + 0.2 == 0.3` false in IEEE 754 floating point?</summary>

- **Concise Answer:** Because `0.1` and `0.2` are repeating fractions in base 2, they must be rounded to 24 or 53 mantissa bits when stored, and the sum of those rounded values differs slightly from the rounded representation of `0.3`.
- **Go Deeper:** Just as $1/3 = 0.333\dots$ cannot be represented finitely in base 10, $1/10 = 0.0001100110011\dots_2$ cannot be represented finitely in base 2. In `binary64`, `0.1 + 0.2` evaluates to `0.30000000000000004`.
- **Likely Follow-Up:** How should you compare two floating-point numbers in code? *Answer:* Check `|a - b| <= epsilon` (or relative tolerance `<= rel_tol * max(|a|, |b|)`).
- **Common Trap:** Using a fixed tiny epsilon like `1e-9` for very large floats (e.g., `1e15`), where the gap between adjacent floats (ULP) is already larger than `1e-9`.
</details>

<details>
<summary>5. [Intermediate] Explain the purpose of the biased exponent in IEEE 754.</summary>

- **Concise Answer:** Adding a bias (127 for single, 1023 for double) turns signed exponents into non-negative integers, allowing two positive floats to be compared lexicographically as unsigned integers.
- **Go Deeper:** Without a bias, comparing two floats would require decoding a two's complement exponent separately. With a bias, `1.0` has a larger bit pattern than `0.5`, and `+0.0` is all zeros (`0x00000000`), which also matches integer zero.
- **Likely Follow-Up:** What exponent range does 8-bit biased exponent encode for normalized numbers? *Answer:* Stored $E \in [1, 254]$, so true exponent $e \in [-126, +127]$ ($E=0$ and $E=255$ are reserved).
- **Common Trap:** Assuming stored $E=0$ means true exponent $-127$ with an implicit `1.`. Actually $E=0$ indicates zero or subnormal numbers with implicit `0.` and exponent $-126$.
</details>

<details>
<summary>6. [Intermediate] What are subnormal (denormalized) numbers and why do they exist?</summary>

- **Concise Answer:** Subnormal numbers ($E=0, M \neq 0$) drop the implicit leading `1.` in favor of `0.` with fixed exponent $1 - \text{bias}$, filling the gap between the smallest normalized number and zero.
- **Go Deeper:** Without subnormals, there would be a sudden jump from $2^{-126}$ down to $0$, causing `a - b == 0` even when `a != b`. Subnormals provide *gradual underflow* at the cost of fewer significant mantissa bits.
- **Likely Follow-Up:** Do subnormals have a performance cost? *Answer:* Yes, on some older/embedded CPUs, subnormal arithmetic triggers microcode assists or stalls unless Flush-To-Zero (FTZ) mode is enabled.
- **Common Trap:** Thinking subnormals extend the *maximum* range of floats. They only extend precision near zero (underflow boundary).
</details>

<details>
<summary>7. [Advanced] Why does floating-point addition fail associativity: `(a + b) + c != a + (b + c)`?</summary>

- **Concise Answer:** Each floating-point operation rounds its result to finite precision; shifting exponents during alignment can discard low-order bits of smaller operands before the next addition.
- **Go Deeper:** For example, with `a = 1e20`, `b = -1e20`, `c = 1.0`: `(a + b) + c = 0.0 + 1.0 = 1.0`, whereas `a + (b + c) = 1e20 + (-1e20) = 0.0` because `1.0` is completely lost when aligned with `-1e20`.
- **Likely Follow-Up:** How does this impact parallel reductions (e.g., OpenMP/GPU)? *Answer:* Parallel summation changes addition order, causing non-deterministic floating-point results across thread counts unless Kahan summation or fixed reduction trees are used.
- **Common Trap:** Assuming `-ffast-math` in compilers is always safe; it reassociates floating-point operations, which can break numerical stability in sensitive algorithms.
</details>

<details>
<summary>8. [Advanced] How does sign extension vs. zero extension work when widening an integer?</summary>

- **Concise Answer:** Zero extension fills new upper bits with `0` (for unsigned integers), whereas sign extension replicates the original MSB into all new upper bits (for two's complement signed integers) to preserve the numeric value.
- **Go Deeper:** In 4-bit two's complement, `-3` is `1101` ($-8 + 4 + 1 = -3$). Sign-extending to 8 bits gives `11111101` ($-128 + 64 + 32 + 16 + 8 + 4 + 1 = -3$). Zero-extending `1101` would wrongly turn `-3` into `+13`.
- **Likely Follow-Up:** What happens in C if you mix `int` and `unsigned int` in an expression? *Answer:* Usual arithmetic conversions promote the signed `int` to `unsigned int` (reinterpreting negative bits as huge positive values), a classic source of subtle bugs.
- **Common Trap:** Forgetting that `char` signedness in C is implementation-defined, so promoting `char` to `int` can zero-extend on ARM (unsigned char) and sign-extend on x86 (signed char).
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Convert the 8-bit two's complement binary `10110110` to decimal.
   - **Solution:** MSB is `1` (negative). Invert bits: `01001001`. Add `1`: `01001010` $= 64 + 8 + 2 = 74$. Value is **$-74$**.
2. **Problem:** Add the 4-bit two's complement numbers `0110` ($+6$) and `0101` ($+5$). Does signed overflow occur?
   - **Solution:** `0110 + 0101 = 1011` ($-5$ in 4-bit two's complement). Two positives produced a negative ($C_{\text{in, MSB}} = 1, C_{\text{out, MSB}} = 0$), so **yes, signed overflow occurs**.
3. **Problem:** Decode the 32-bit IEEE 754 hex value `0x41200000` into decimal.
   - **Solution:** Binary: `0 | 10000010 | 01000000000000000000000`.
     $S = 0$ (positive). $E = 130 \implies \text{exp} = 130 - 127 = 3$. $M = 0.25$ ($\texttt{.01}_2$).
     Value $= (1 + 0.25) \times 2^3 = 1.25 \times 8 = \mathbf{10.0}$.

## 14. Further Reading
- [IEEE 754 Standard Overview — Wikipedia](https://en.wikipedia.org/wiki/IEEE_754)
- [What Every Computer Scientist Should Know About Floating-Point Arithmetic (David Goldberg)](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)
- [MIT 6.004 Computation Structures — Information & Representation](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/)

---
**Navigation:** [Previous: —](#) | [Module Index](./README.md) | [Next: Boolean Algebra and Logic Gates](./01-boolean-algebra-and-logic-gates.md)
