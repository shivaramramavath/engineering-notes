# Instruction Formats and Addressing Modes

> **Summary:** Instruction formats define how a binary machine word is partitioned into opcode and operand fields, while addressing modes specify the rules for computing an operand's effective address.

| Attribute | Details |
| :--- | :--- |
| **Subject** | COA |
| **Level** | Intermediate |
| **Prerequisites** | [CPU Organisation and Instruction Cycle](./03-cpu-organisation-and-instruction-cycle.md) |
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
- **Instruction Format:** The bit-level layout of a machine instruction (e.g., 3-address, 2-address, 1-address, 0-address/stack; fixed-length vs. variable-length).
- **Addressing Modes:** The mechanisms an Instruction Set Architecture (ISA) provides to locate operands—ranging from constants embedded in the instruction (**Immediate**) to pointers in registers (**Register Indirect**) and indexed array offsets (**Base + Scaled Index + Displacement**).

## 2. Why It Exists
Instruction bits are scarce (typically 32 bits in RISC). You cannot fit two 64-bit memory addresses inside a 32-bit instruction! Addressing modes solve this by letting small register IDs (5 bits for 32 registers) and short offsets represent full 64-bit pointers, array indexing (`arr[i]`), struct fields (`ptr->field`), and position-independent branches (`PC + offset`).

## 3. Intuition & Analogy
Imagine asking someone to hand you a document:
- **Immediate:** "Here is the number `42` written right on this sticky note."
- **Register Direct:** "Look in desk drawer #3 (`R3`)."
- **Direct (Absolute):** "Go to filing cabinet address `0x2000`."
- **Register Indirect:** "Drawer #3 (`R3`) holds a slip of paper with the cabinet address on it."
- **Base + Displacement:** "Take the cabinet address in `R3` and walk `16` folders further (`ptr->field`)."
- **PC-Relative:** "Walk `5` steps forward from where you are standing right now."

## 4. How It Works
```mermaid
flowchart TD
    I["32-bit Instruction Word"] --> OP["Opcode (Operation)"]
    I --> M["Mode / Funct"]
    I --> R1["Reg Rs1"]
    I --> R2["Reg Rs2 / Imm"]
    M -->|Immediate| EA1["Operand = Imm"]
    M -->|Register| EA2["Operand = Reg[Rs1]"]
    M -->|Base + Offset| EA3["EA = Reg[Rs1] + SignExt(Imm); Operand = Mem[EA]"]
    M -->|PC-Relative| EA4["EA = PC + SignExt(Imm)"]
```

### Instruction Address Count (3, 2, 1, 0-Address)
For `X = (A + B) * (C + D)`:
- **3-Address (`OP dst, src1, src2`):** `ADD R1, A, B` — shortest instruction count, common in RISC.
- **2-Address (`OP dst/src1, src2`):** `MOV R1, A; ADD R1, B` — overwrites one operand, used in x86.
- **1-Address (Accumulator `AC`):** `LOAD A; ADD B` — implicit accumulator register.
- **0-Address (Stack):** `PUSH A; PUSH B; ADD` — operands popped/pushed on hardware/VM stack (JVM bytecode, WebAssembly).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Opcode** | Bits identifying the operation to perform (`ADD`, `LW`, `BEQ`). |
| **Effective Address (EA)** | The final computed memory address of an operand after applying the addressing mode. |
| **Expanding Opcode** | Encoding scheme that gives instructions with fewer operands more opcode bits, maximizing instruction density. |
| **PC-Relative Addressing** | `EA = PC + offset`; enables Position-Independent Code (PIC) and short branch encodings. |
| **Indexed / Scaled Addressing** | `EA = Base + Index * Scale + Disp`; maps directly to `arr[i]` where `Scale` is `1, 2, 4, 8` bytes. |
| **Auto-Increment / Decrement** | Uses `Reg` as a pointer and automatically adds/subtracts operand size (ideal for stack push/pop and loops). |

## 6. Worked Example / Numerical

### Example A: Expanding Opcode Design
Suppose a 16-bit instruction processor has 16 registers (4 bits per register). It needs:
- **14** two-address instructions (`Op | R1 | R2`)
- **30** one-address instructions (`Op | R1`)
- Remaining encodings for zero-address instructions (`Op`).

1. Total encodings = $2^{16} = 65536$.
2. Two-address format uses 4 + 4 = 8 bits for registers, leaving **8 bits**? Wait: 16 - 8 = 8 bits? Let's check 4-bit opcode: $2^4 = 16$ slots, each slot has $2^8 = 256$ register pairs.
   - Actually, with 4-bit primary opcode ($0..15$):
   - Use opcodes `0000`–`1101` (14 opcodes) for the **14 two-address** instructions.
   - That leaves **2** primary opcode slots (`1110`, `1111`), each with $2^4 = 16$ sub-opcodes in the `R1` field $\implies 2 \times 16 = 32$ one-address slots!
   - Use **30** of those for the 30 one-address instructions, leaving **2** one-address slots.
   - Each remaining slot has $2^4 = 16$ patterns in `R2`, giving $2 \times 16 = \mathbf{32}$ zero-address instructions.

### Example B: Effective Address Calculation
Given `PC = 0x1000` (next PC = `0x1004`), `R1 = 0x2000`, `R2 = 5`, `Mem[0x2008] = 0xDEAD`:
- **Immediate `#10`:** Value = `10`.
- **Base + Displacement `8(R1)`:** `EA = 0x2000 + 8 = 0x2008` $\implies$ Operand = `0xDEAD`.
- **Scaled Index `[R1 + R2*4]`:** `EA = 0x2000 + 5*4 = 0x2014`.
- **PC-Relative `BEQ +16`:** `EA = 0x1004 + 16 = 0x1014`.

## 7. Advantages, Disadvantages & Trade-Offs
- **Fixed-Length (32-bit RISC) vs. Variable-Length (1–15 byte x86):**
  - *Fixed-Length:* `PC + 4` is trivial, instructions align cleanly, and parallel superscalar decoding is fast; however, code size is larger.
  - *Variable-Length:* High code density (better I-cache hit rate), but decoding requires scanning byte-by-byte prefixes to find instruction boundaries.
- **Rich Addressing Modes vs. Load-Store:**
  - *Rich (CISC):* Fewer instructions per program, but variable instruction latency and complex memory-operand pipeline hazards.
  - *Load-Store (RISC):* Only `Load`/`Store` touch memory; ALU ops use registers only, keeping pipelines uniform.

## 8. Comparison Table
| Addressing Mode | Formula | Memory Reads (excl. fetch) | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **Immediate** | `Operand = Imm` | 0 | Constants (`i + 1`, bitmasks) |
| **Register Direct** | `Operand = Reg[R]` | 0 | Local variables, loop counters |
| **Direct / Absolute** | `EA = Addr` | 1 | Global / static variables |
| **Register Indirect** | `EA = Reg[R]` | 1 | Dereferencing pointers (`*p`) |
| **Base + Displacement** | `EA = Reg[R] + Disp` | 1 | Struct fields (`p->x`), stack frames (`[rbp - 8]`) |
| **Base + Scaled Index** | `EA = Base + Idx*S + Disp` | 1 | Array indexing (`arr[i]`) |
| **PC-Relative** | `EA = PC + Disp` | 0 (for branch) / 1 (for data) | Branches, Position-Independent Code (ASLR) |

## 9. Real-World Usage
- **Stack Frame Access:** Local variables and function arguments are accessed via **Base + Displacement** relative to the Stack Pointer (`RSP`/`SP`) or Frame Pointer (`RBP`/`FP`).
- **Position-Independent Executables (PIE) & ASLR:** Shared libraries (`.so`/`.dll`) use **PC-Relative** (`RIP`-relative on x86-64) addressing so code can be loaded at any random virtual address for security without rewriting pointers.
- **Bytecode VMs (JVM, CPython, WebAssembly):** Use **0-address stack instructions** (`IADD`, `ILOAD`) for compact, architecture-neutral bytecode.

## 10. Common Misconceptions
1. **"Register Direct and Register Indirect are the same."** False. Register Direct uses the value *inside* the register (`R1`); Register Indirect treats the value inside `R1` as a *memory address* (`Mem[R1]`).
2. **"Immediate mode can hold any 64-bit constant."** False. In a 32-bit fixed instruction, immediates are limited (e.g., 12-bit or 16-bit); loading a 64-bit constant takes multiple instructions (`LUI` + `ADDI`).
3. **"0-address stack machines have no registers."** Physically they still have internal registers (`SP`, `TOS`, `PC`)—just no programmer-visible general-purpose register operands in instructions.

## 11. Quick Revision
- 3-address = shortest program; 0-address (stack) = shortest instructions.
- **Immediate** = constant in instruction; **Direct** = address in instruction; **Indirect** = address in register/memory.
- **Base + Displacement** = struct fields & stack locals; **Scaled Index** = arrays (`arr[i]`).
- **PC-Relative** = branches and Position-Independent Code (PIC / ASLR).
- Expanding opcodes trade operand bits for more opcode encodings.
- **1-Minute Spoken Interview Answer:** "Instruction formats balance code density against decode simplicity: fixed-length 32-bit RISC instructions make parallel decoding easy, while variable-length x86 instructions pack code tightly. Addressing modes let short instruction fields reference full 64-bit data—Immediate for constants, Register for locals, Base-plus-Displacement for struct fields and stack frames, Scaled-Index for arrays, and PC-Relative for branches and position-independent shared libraries."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare Immediate, Direct, and Indirect addressing modes.</summary>

- **Concise Answer:** Immediate embeds the constant operand directly in the instruction; Direct embeds the memory address of the operand; Indirect specifies a register (or memory word) that holds the pointer to the operand.
- **Go Deeper:** Immediate requires 0 extra memory reads, Direct requires 1 memory read, and Memory Indirect (`Mem[Mem[addr]]`) requires 2 memory reads.
- **Likely Follow-Up:** Which C construct maps to Register Indirect? *Answer:* Pointer dereference (`*ptr`).
- **Common Trap:** Confusing Direct (`Mem[addr]`) with Immediate (`addr` itself is the value).
</details>

<details>
<summary>2. [Basic] Why is PC-relative addressing so important in modern operating systems?</summary>

- **Concise Answer:** Because computing `EA = PC + offset` makes code **position-independent**, allowing shared libraries and ASLR-randomized binaries to execute at any virtual address without patching jump targets.
- **Go Deeper:** Since branches and nearby globals stay at the same *distance* from the current `PC` regardless of where the binary is mapped, `PC + offset` remains valid.
- **Likely Follow-Up:** What is ASLR? *Answer:* Address Space Layout Randomization, a security defense that randomizes code/stack/heap base addresses to thwart return-oriented programming.
- **Common Trap:** Thinking PC-relative uses `PC` *before* increment on all architectures—on RISC-V it uses the branch's own `PC`, whereas on x86-64 `RIP`-relative uses the *next* instruction's `RIP`.
</details>

<details>
<summary>3. [Basic] How does Base + Displacement addressing map to C structs and stack frames?</summary>

- **Concise Answer:** The Base register holds the starting address of the struct or stack frame (`FP`/`SP`), and the constant Displacement is the compile-time byte offset of the field or local variable (`EA = Base + Offset`).
- **Go Deeper:** For `struct Node { int val; int next_id; };`, `p->next_id` compiles to `LW R2, 4(R1)` where `R1` holds `p` and `4` is the byte offset of `next_id`.
- **Likely Follow-Up:** Why are struct fields often padded by the compiler? *Answer:* To align multi-byte fields to natural address boundaries (e.g., 4-byte `int` at multiples of 4) so hardware fetches them in a single memory cycle.
- **Common Trap:** Confusing Base + Displacement (constant offset, variable pointer) with Indexed addressing (constant base, variable index).
</details>

<details>
<summary>4. [Intermediate] Compare 3-address, 2-address, 1-address, and 0-address instruction formats.</summary>

- **Concise Answer:** 3-address (`ADD R1, R2, R3`) preserves both sources and needs fewest instructions; 2-address (`ADD R1, R2`) overwrites one source; 1-address uses an implicit Accumulator; 0-address uses an implicit Stack (`PUSH/ADD`).
- **Go Deeper:** 0-address has the smallest individual instruction size (just opcode for `ADD`) but requires the highest total instruction count due to `PUSH`/`POP` traffic.
- **Likely Follow-Up:** Why do JVM and WebAssembly use 0-address stack bytecode? *Answer:* Compact wire size and independence from the host CPU's physical register count; the JIT compiler later translates it to host registers.
- **Common Trap:** Assuming 0-address machines execute faster because instructions are shorter—more instructions and stack memory traffic often hurt unless JIT-compiled.
</details>

<details>
<summary>5. [Intermediate] How do you load a 32-bit or 64-bit constant on a RISC CPU with 32-bit fixed instructions?</summary>

- **Concise Answer:** Using a two-instruction sequence: one instruction loads the upper bits (`LUI` — Load Upper Immediate) and a second adds/ORs the lower 12–16 bits (`ADDI`/`ORI`).
- **Go Deeper:** On RISC-V (32-bit), `LUI rd, imm20` places 20 bits into bits `31:12` (zeroing `11:0`), and `ADDI rd, rd, imm12` fills the lower 12 bits (note: if bit 11 is `1`, `ADDI` sign-extends negative, so the assembler adds `1` to `imm20`).
- **Likely Follow-Up:** How does x86 load a 64-bit immediate? *Answer:* `MOVABS RAX, imm64` encodes a 10-byte variable-length instruction!
- **Common Trap:** Forgetting that `ADDI` sign-extends its 12-bit immediate, which requires adjusting the upper 20 bits when bit 11 is `1`.
</details>

<details>
<summary>6. [Intermediate] What is an expanding opcode and why is it used?</summary>

- **Concise Answer:** An expanding opcode allocates shorter opcodes to instructions with more operand fields and longer opcodes to instructions with fewer operands, packing more instructions into a fixed word width.
- **Go Deeper:** By reserving one or more patterns of the primary opcode as "escape" codes, the decoder knows to interpret the unused operand bits as additional opcode bits.
- **Likely Follow-Up:** What is the trade-off? *Answer:* Slightly more complex decoding logic than a fixed-position opcode field.
- **Common Trap:** Over-allocating primary opcodes so that 0 escape slots remain for 1-address or 0-address instructions.
</details>

<details>
<summary>7. [Advanced] Why does x86-64's `[Base + Index*Scale + Disp]` addressing mode exist, and how does it help arrays?</summary>

- **Concise Answer:** It computes `EA = Base + Index * Scale + Disp` in hardware in a single instruction, directly matching C array-of-structs access like `arr[i].field` where `Scale` $\in \{1, 2, 4, 8\}$ is the element size.
- **Go Deeper:** Without scaled indexing, a RISC CPU must execute a separate shift instruction (`SLLI R3, R2, 2` for `i * 4`) before adding to the base pointer.
- **Likely Follow-Up:** Does this complex addressing mode break pipelining? *Answer:* Modern x86 CPUs split memory-ALU instructions into internal RISC-like $\mu\text{ops}$ (Address Generation Unit + ALU).
- **Common Trap:** Thinking `Scale` can be any integer like `3` or `12`—hardware only supports powers of 2 (`1, 2, 4, 8`) because multiplication is just a hardwired 0–3 bit shift.
</details>

<details>
<summary>8. [Advanced] What is memory alignment and what happens on an unaligned access?</summary>

- **Concise Answer:** An $n$-byte access is aligned if its address is a multiple of $n$. Unaligned accesses may span two cache lines or memory words, causing either a hardware alignment fault (strict RISC) or a multi-cycle performance penalty (x86).
- **Go Deeper:** On 64-bit systems, a 4-byte `int` at `0x1003` crosses the 8-byte boundary `0x1008` or even a 64-byte cache-line boundary (`0x103F`–`0x1042`), forcing two cache lookups and a barrel-shift merge.
- **Likely Follow-Up:** Can unaligned accesses break atomicity? *Answer:* Yes! Lock-free atomic operations (`LOCK CMPXCHG`) across a cache-line split can stall the entire memory bus (split-lock) or lose atomicity.
- **Common Trap:** Assuming x86 handles unaligned access with zero cost—crossing a cache line or 4 KB page boundary still incurs heavy penalties.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Write assembly-style instructions for `Y = (A - B) / (C + D)` using a **3-address** format vs. a **0-address (stack)** format.
   - **Solution:**
     - *3-address:* `SUB R1, A, B`; `ADD R2, C, D`; `DIV Y, R1, R2` (3 instructions).
     - *0-address:* `PUSH A; PUSH B; SUB; PUSH C; PUSH D; ADD; DIV; POP Y` (8 instructions).
2. **Problem:** A 32-bit instruction has a 6-bit opcode, two 5-bit register fields, and an immediate field. What is the signed range of the immediate?
   - **Solution:** Immediate bits $= 32 - 6 - 5 - 5 = 16$ bits. Signed two's complement range is $[-2^{15}, 2^{15}-1] = \mathbf{[-32768, +32767]}$.
3. **Problem:** Given `R1 = 0x4000`, `R2 = 6`, compute the effective address for `[R1 + R2*8 + 16]`.
   - **Solution:** `0x4000 + (6 * 8) + 16 = 0x4000 + 64 = 0x4000 + 0x40 = 0x4040`.

## 14. Further Reading
- [RISC-V Instruction Set Manual — Base ISA Formats](https://riscv.org/technical/specifications/)
- [x86-64 Addressing Modes — OSDev Wiki](https://wiki.osdev.org/X86-64_Instruction_Encoding)
- [Patterson & Hennessy — Computer Organization and Design](https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6)

---
**Navigation:** [Previous: CPU Organisation and Instruction Cycle](./03-cpu-organisation-and-instruction-cycle.md) | [Module Index](./README.md) | [Next: RISC vs CISC](./05-risc-vs-cisc.md)
