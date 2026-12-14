# Lexical Analysis

> **Summary:** Lexical analysis (scanning) is the first phase of a compiler, converting a raw stream of characters into a stream of meaningful tokens using finite automata while stripping whitespace and comments.

| Attribute | Details |
| :--- | :--- |
| **Subject** | TOC & Compilers |
| **Level** | Beginner |
| **Prerequisites** | [Finite Automata and Regular Expressions](./00-finite-automata-and-regular-expressions.md), [Compiler Phases](./04-compiler-phases.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–30 min |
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
**Lexical Analysis** (implemented by a **lexer** or **scanner**) is the first phase of the compiler front-end. It reads the source file character-by-character and groups characters into **tokens**—pairs of `(token_type, lexeme_value)` such as `(ID, "count")`, `(NUMBER, "42")`, `(PLUS, "+")`, or `(KEYWORD_IF, "if")`.

At the same time, the lexer discards non-semantic characters (whitespace, comments) and records line/column numbers for error reporting. Under the hood, lexers are built from **Regular Expressions** compiled into a **DFA**.

## 2. Why It Exists
- **Simplifies the Parser:** Without a lexer, the parser's CFG would have to deal with individual characters, comments, and whitespace between every symbol—making grammars bloated and slow.
- **Speed ($O(n)$ I/O & Scanning):** Character-level scanning using a DFA (and two-buffer input reading) is much faster than running a full stack-based parser on every character.
- **Portability:** Character encoding details (UTF-8, `\r\n` vs `\n`) are isolated in the lexer.

## 3. Intuition & Analogy
Think of **reading a book**:
- Your eyes don't pass individual letters (`t`, `h`, `e`, ` `, `c`, `a`, `t`) directly to your brain's grammar processor.
- Instead, your visual cortex groups letters into **words** and **punctuation** (`the`, `cat`), ignoring spaces between words—that's **lexical analysis**.
- Then your grammar processor checks if `[Article] [Noun] [Verb]` forms a valid sentence—that's **parsing**.

## 4. How It Works
A lexer combines regex specifications for all token types into a single DFA and applies **Maximal Munch** and **Rule Priority**:

```mermaid
flowchart LR
    CH["Character Stream<br/>'if (x1 >= 10)'"] --> BUF["Input Buffering<br/>(Sentinel / Two-Buffer)"]
    BUF --> DFA["Combined Token DFA<br/>(Longest Match + Priority)"]
    DFA --> TOK["Token Stream<br/>(IF), (LPAREN), (ID,'x1'), (GE), (NUM,'10'), (RPAREN)"]
```

1. **Regex $\to$ Combined NFA $\to$ DFA:** Each token pattern ($R_1, R_2, \dots, R_k$) is converted to an NFA, joined from a common start state via $\epsilon$-transitions, and converted into a single DFA.
2. **Maximal Munch (Longest Match):** The lexer keeps advancing until no valid transition exists (dead state), then backs up to the *last* accepting state visited. Thus `iffy` is lexed as `ID("iffy")`, not `IF` followed by `ID("fy")`, and `>=` is `GE`, not `GT` + `ASSIGN`.
3. **Rule Priority (Tie-Breaking):** If a lexeme matches two patterns of the same length (e.g., `if` matches both `KEYWORD_IF` and `ID`), the rule listed first (keywords before identifiers) wins.
4. **Input Buffering (Sentinels):** Uses two alternating $N$-byte buffers with an `EOF` sentinel at the end of each buffer so the inner loop checks for end-of-buffer only once per sentinel instead of once per character.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Token** | A categorized unit passed to the parser, e.g., `<TokenType, AttributeValue>`. |
| **Lexeme** | The actual substring from the source code that matched a token pattern (e.g., `"count"`). |
| **Pattern** | The regular expression defining what lexemes belong to a token type (e.g., `[a-zA-Z_][a-zA-Z0-9_]*`). |
| **Maximal Munch** | The rule that the lexer always consumes the *longest* possible prefix that forms a valid token. |
| **Input Buffering** | Two-buffer scheme with `lexemeBegin` and `forward` pointers plus sentinels to minimize disk/memory checks. |
| **Lexical Error** | A character sequence that matches no token pattern (e.g., `@` in C, or an unterminated string literal). |
| **Panic-Mode Recovery** | Skipping characters until a valid token start is found after a lexical error. |

## 6. Worked Example / Numerical
**Problem:** Trace **Maximal Munch** and **Priority** on the input `while_1 >= 100` using these ordered rules:
1. `WHILE`: `while`
2. `ID`: `[a-zA-Z_][a-zA-Z0-9_]*`
3. `GE`: `>=`
4. `GT`: `>`
5. `NUM`: `[0-9]+`
6. `WS`: `[ \t\n]+` (skip)

**Step-by-Step Trace:**
1. Start at `w`:
   - Reads `w`, `h`, `i`, `l`, `e` $\to$ matches `WHILE` *and* `ID` (length 5).
   - Looks ahead: next char is `_`! Can `ID` continue? **Yes** (`while_` is still a valid `ID`).
   - Continues reading `1` $\to$ `while_1`. Next char is `' '` (fails `ID`).
   - Longest match is length 7 (`ID`, `"while_1"`). Emit `(ID, "while_1")`.
2. Next char `' '` $\to$ matches `WS` (skip).
3. Start at `>`:
   - Reads `>` (matches `GT`), looks ahead at `=` $\to$ `>=` matches `GE`. Next char `' '` fails.
   - Longest match is length 2: emit `(GE, ">=")`.
4. Next char `' '` $\to$ matches `WS` (skip).
5. Start at `1`:
   - Reads `1`, `0`, `0` $\to$ hits end of input. Emit `(NUM, "100")`.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Cleanly separates character-level scanning from syntax; $O(n)$ performance via DFAs; easy to maintain or regenerate with tools like `flex`.
- **Disadvantages:** **Maximal Munch can surprise language designers**—famously in pre-C++11, `vector<vector<int>>` was lexed with `>>` as the right-shift token `RSHIFT` instead of two `>` tokens! (Modern C++/Java/Rust parsers handle this in the parser or split `>>` when inside template arguments.)
- **Hand-Written vs. Generated Lexers:** Generated lexers (`flex`) are quick to specify, while hand-written lexers (used in Clang, GCC, `rustc`, Go) are often faster, give better error messages, and handle context-sensitive quirks (like Python indentation `INDENT`/`DEDENT` or C++ `>>`).

## 8. Comparison Table
| Feature | Hand-Written Lexer | Table-Driven Generated Lexer (`flex`) |
| :--- | :--- | :--- |
| **Implementation** | `switch` / `if-else` loop in C/Rust/Go | Regexes compiled to DFA transition tables |
| **Performance** | Very fast (great branch prediction, no table indirection) | Fast ($O(n)$), slight cache overhead for large DFA tables |
| **Error Messages** | Rich, custom diagnostics (e.g., Clang/Rust) | Basic unless heavily customized |
| **Context Sensitivity** | Easy (e.g., Python `INDENT`/`DEDENT`, heredocs) | Requires start conditions / hacks |
| **Maintainability** | More boilerplate code | Very concise declarative spec |

## 9. Real-World Usage
- **Production Compilers:** Clang, GCC, `rustc`, and Go's `go/scanner` all use **hand-written** lexers for speed and diagnostic quality.
- **Lexer Generators:** `flex` (C/C++), `JFlex` (Java), `Logos` (Rust), and `ANTLR` generate DFA-based lexers from regex rules.
- **Syntax Highlighting & Editors:** TextMate grammars and CodeMirror tokenizers use regex/DFA lexing to colorize code in real time.
- **Python Indentation:** Python's lexer maintains a small indentation stack to emit synthetic `INDENT` and `DEDENT` tokens from leading whitespace.

## 10. Common Misconceptions
1. **"The lexer builds the parse tree."** — False! The lexer only produces a flat stream of tokens. Building the parse tree/AST is the **parser's** job.
2. **"Keywords are recognized by the parser, not the lexer."** — Usually false: most lexers recognize keywords directly (via DFA or a keyword hash table lookup on `ID` tokens to keep the DFA small).
3. **"Lexers never need any state beyond a DFA."** — Mostly true, *except* for features like nested comments (`/* /* */ */` in Rust/Haskell, which require a nesting counter) or Python's `INDENT`/`DEDENT` stack.
4. **"Longest match means the lexer scans the entire file before emitting the first token."** — False! It only looks ahead until the DFA hits a dead state (usually just 1–2 characters past the end of the current token).

## 11. Quick Revision
- **Input/Output:** Character stream $\to$ Token stream (`<type, lexeme>`).
- **Powered By:** Regular expressions compiled to DFAs ($O(n)$ time).
- **Two Core Rules:** **Maximal Munch** (longest match) + **Rule Priority** (tie-breaker, e.g., keywords over identifiers).
- **Strips:** Whitespace and comments (except where significant, like Python indentation).
- **1-Minute Spoken Interview Answer:** "Lexical analysis is the first phase of a compiler, which converts a raw character stream into a sequence of tokens while stripping whitespace and comments. Under the hood, token patterns are written as regular expressions and compiled into a single DFA for linear-time scanning. When matching, the lexer follows two key rules: maximal munch—always consuming the longest valid token prefix—and rule priority, such as matching keywords before generic identifiers. While tools like flex generate table-driven lexers, modern compilers like Clang and rustc often use hand-written lexers for better error diagnostics and handling edge cases like C++ nested templates."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a token, a pattern, and a lexeme?</summary>

- **Concise Answer (2–5 sentences):** A **pattern** is the rule (regular expression) describing a category of strings, such as `[0-9]+`. A **lexeme** is the actual substring in the source code that matches the pattern, such as `"42"`. A **token** is the structured pair `(TOKEN_TYPE, attribute)` emitted to the parser, such as `(NUMBER, 42)`.
- **Go Deeper:** For single-representation tokens like `;` or `+`, the attribute value isn't needed—only the token type `(SEMI)` or `(PLUS)`.
- **Likely Follow-Up:** *Does the lexer store identifier strings directly in every token?* Often it interns them in a string pool or Symbol Table and stores a pointer/ID to save memory.
- **Common Trap:** Mixing up "lexeme" (the raw text `"count"`) with "token" (the category `ID`).
</details>

<details>
<summary>2. [Basic] Explain the "Maximal Munch" (Longest Match) rule with an example.</summary>

- **Concise Answer (2–5 sentences):** Maximal Munch means the lexer always consumes the longest possible prefix of the remaining input that matches any valid token pattern. For example, on `iffy`, it emits a single `ID("iffy")` token rather than `IF` followed by `ID("fy")`; on `===`, it emits `STRICT_EQ` rather than `EQ` + `ASSIGN`.
- **Go Deeper:** To implement this, the DFA tracks the *last* accepting state seen and its input position. When it hits a dead state, it rewinds the input pointer back to that last accepting position and emits that token.
- **Likely Follow-Up:** *When can Maximal Munch cause a bug in language design?* In C++98, `vector<vector<int>>` had `>>` lexed as a single right-shift operator `>>` instead of two closing `>` angle brackets.
- **Common Trap:** Thinking Maximal Munch breaks ties between equal-length matches—equal-length ties are broken by **rule priority**, not Maximal Munch.
</details>

<details>
<summary>3. [Intermediate] How does a lexer distinguish keywords (like `if`, `while`) from identifiers without blowing up the DFA?</summary>

- **Concise Answer (2–5 sentences):** There are two approaches: (1) include all keywords in the DFA with higher priority than `ID`, or (2) lex all words as `ID` first and look up the lexeme in a **perfect hash table** (or trie) of reserved keywords. Production compilers almost always use the hash-table/switch-on-length approach to keep the DFA tiny and fast.
- **Go Deeper:** Using `gperf` (GNU perfect hash generator), checking whether an identifier is one of ~50 keywords takes $O(1)$ with zero collisions.
- **Likely Follow-Up:** *What about "contextual keywords" like `async` or `override` in C++?* They are lexed as `ID` and checked by the parser only in specific syntactic positions, preserving backward compatibility.
- **Common Trap:** Assuming keywords *must* be hardcoded into the DFA transitions.
</details>

<details>
<summary>4. [Intermediate] Why is lexical analysis separated from syntax analysis (parsing) instead of having the parser read characters directly?</summary>

- **Concise Answer (2–5 sentences):** Separating them keeps the parser's grammar clean (no whitespace/comment rules cluttering every production), improves performance (DFAs scan characters faster than stack-based parsers), and isolates input buffering and character encoding (UTF-8) in one module.
- **Go Deeper:** "Scannerless parsing" (e.g., PEG parsers) does exist, but even then, separating character-level rules from structural rules is standard for maintainability.
- **Likely Follow-Up:** *Can a lexer and parser run in the same pass?* Yes—typically the parser calls `lexer.nextToken()` on demand (pull model) rather than materializing all tokens in memory first.
- **Common Trap:** Saying "a CFG cannot express regular tokens"—a CFG *can* express regular languages, it's just slower and much messier to do so.
</details>

<details>
<summary>5. [Intermediate] How does two-buffer input buffering with sentinels speed up a lexer?</summary>

- **Concise Answer (2–5 sentences):** Reading a file one `fgetc()` at a time is too slow, and checking `if (ptr >= buffer_end)` on every character adds a branch to the hottest loop. By placing a special sentinel value (`EOF`) at the end of each fixed-size buffer (e.g., 4 KB), the lexer only checks for buffer-end when it actually encounters `EOF`—turning two checks per character into one.
- **Go Deeper:** Two alternating buffers are used so that if a long token spans the boundary between Buffer 1 and Buffer 2, `lexemeBegin` remains valid in Buffer 1 while `forward` loads and scans Buffer 2.
- **Likely Follow-Up:** *What happens if a single token (like a huge string literal) is longer than the buffer size?* Modern lexers either mmap the whole file or grow a dynamic buffer for long literals.
- **Common Trap:** Thinking `EOF` sentinel means the entire file is loaded into one giant array—classic Dragon Book buffering uses two fixed-size halves.
</details>

<details>
<summary>6. [Intermediate] Why can't a pure regex-based lexer handle nested comments like `/* outer /* inner */ outer */`?</summary>

- **Concise Answer (2–5 sentences):** Matching arbitrarily deep nested delimiters is equivalent to balanced parentheses $\{a^n b^n\}$, which is a Context-Free Language, not Regular. A pure DFA cannot count unbounded nesting depth.
- **Go Deeper:** Languages that allow nested comments (like Rust, Kotlin, Swift, Haskell) either handle them in a hand-written lexer using an integer `nesting_depth` counter, or use start-conditions with a stack in `flex`.
- **Likely Follow-Up:** *How does C avoid this problem?* C forbids nested `/* ... */` comments—the first `*/` closes the comment, which *is* regular.
- **Common Trap:** Trying to write a "clever" regex to match arbitrary nesting depth.
</details>

<details>
<summary>7. [Advanced] How does Python's lexer handle indentation-based blocks (`INDENT`/`DEDENT`)?</summary>

- **Concise Answer (2–5 sentences):** Python's lexer maintains a stack of indentation levels (initialized to `[0]`). At the start of each logical line, it compares the leading whitespace count $k$ to the top of the stack: if $k > \text{top}$, it pushes $k$ and emits `INDENT`; if $k < \text{top}$, it pops until matching $k$ and emits one `DEDENT` per pop (raising `IndentationError` if $k$ isn't on the stack).
- **Go Deeper:** Notice that one line can emit *multiple* `DEDENT` tokens at once when closing several nested blocks, and that indentation is ignored inside parentheses/brackets (`(...)`, `[...]`, `{...}`) using a bracket-nesting counter.
- **Likely Follow-Up:** *Why does emitting `INDENT`/`DEDENT` tokens help the parser?* It turns indentation into explicit block delimiters (just like `{` and `}` in C), keeping Python's grammar a standard CFG!
- **Common Trap:** Thinking Python's parser measures whitespace directly instead of the lexer converting it into `INDENT`/`DEDENT` tokens.
</details>

<details>
<summary>8. [Advanced] What is a "lexer hack" in C, and why does `typedef` create a feedback loop from the parser/symbol table to the lexer?</summary>

- **Concise Answer (2–5 sentences):** In C, the syntax `T * x;` means "declare `x` as pointer to `T`" if `T` is a `typedef` name, or "multiply `T` by `x`" if `T` is a variable! To parse this without ambiguity, the lexer must query the Symbol Table to decide whether to emit `TYPE_NAME` or `IDENTIFIER` for `T`.
- **Go Deeper:** This violates pure phase separation because the Symbol Table (normally populated during semantic analysis) must be updated by the parser as soon as a `typedef` is parsed, so the lexer sees it for the very next token.
- **Likely Follow-Up:** *How do newer languages like Rust or Go avoid the lexer hack?* They use explicit keywords (`let`, `var`, `fn`, `type`) before declarations so type names and variable names never collide in the grammar.
- **Common Trap:** Assuming lexical analysis is always 100% independent of the symbol table in every language.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given tokens `INT` (`int`), `ID` (`[a-z]+`), `EQ` (`==`), `ASSIGN` (`=`), `SEMI` (`;`), trace the lexer output on `int integer==x;`.
- **Solution:**
  1. `int` $\to$ next char is `' '` $\to$ `(INT, "int")` (priority over `ID`).
  2. `integer` $\to$ Maximal Munch reads all 7 letters (not `INT` + `ID("eger")`) $\to$ `(ID, "integer")`.
  3. `==` $\to$ Maximal Munch matches `EQ` (not `ASSIGN` + `ASSIGN`) $\to$ `(EQ, "==")`.
  4. `x` $\to$ `(ID, "x")`.
  5. `;` $\to$ `(SEMI, ";")`.

**Problem 2:** Why is a regular expression for C-style single-line comments `//[^\n]*` safe from catastrophic backtracking, whereas `/*.**/` is buggy?
- **Solution:** `//[^\n]*` stops at the first newline. `/*.**/` is buggy for two reasons: (1) `.` usually doesn't match `\n`, and (2) `.*` is greedy—on `/* a */ x = 1; /* b */`, it would swallow `x = 1;` as part of one giant comment! A proper DFA uses `/*([^*]|\*+[^*/])*\*+/` (or a non-greedy state machine).

## 14. Further Reading
- [Crafting Interpreters — Scanning](https://craftinginterpreters.com/scanning.html)
- [Dragon Book (Ch. 3) — Lexical Analysis](https://en.wikipedia.org/wiki/Lexical_analysis)
- [Eli Bendersky — The Lexer Hack in C](https://eli.thegreenplace.net/2007/11/24/the-context-sensitivity-of-cs-grammar/)

---
**Navigation:** [Previous: Compiler Phases](./04-compiler-phases.md) | [Module Index](./README.md) | [Next: Parsing: Top-Down and Bottom-Up](./06-parsing-top-down-bottom-up.md)
