# CPU Organisation and Instruction Cycle

> **Summary:** A CPU executes programs by repeatedly running the fetch–decode–execute–writeback instruction cycle across its datapath (registers, ALU, buses) orchestrated by the control unit.

| Attribute | Details |
| :--- | :--- |
| **Subject** | COA |
| **Level** | Beginner |
| **Prerequisites** | [Combinational and Sequential Circuits Overview](./02-combinational-and-sequential-circuits-overview.md) |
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
**CPU Organisation** describes the internal hardware components of a processor—the **Arithmetic Logic Unit (ALU)**, **Register File**, **Control Unit (CU)**, and **Internal/System Buses**—and how they coordinate to run the **Instruction Cycle** (Fetch $\to$ Decode $\to$ Execute $\to$ Memory/Writeback $\to$ Interrupt Check).

## 2. Why It Exists
Unlike fixed-function circuits (like a hardware multiplier), a **stored-program computer** (von Neumann architecture) keeps both instructions and data in memory. The CPU needs a general-purpose loop (the instruction cycle) and specialized internal registers (`PC`, `IR`, `MAR`, `MDR`) to fetch arbitrary instructions, decode them into control signals, and execute them sequentially.

## 3. Intuition & Analogy
Think of a chef following a recipe book:
- **Program Counter (PC):** The bookmark pointing to the current recipe step.
- **Instruction Register (IR):** Holding the current step in your short-term memory while you read it.
- **Control Unit (CU):** Your brain translating "chop 2 onions" into hand movements (control signals).
- **Registers:** The small prep bowls on the counter (instant access).
- **Main Memory (RAM):** The pantry across the kitchen (large, slower to reach).
- **ALU:** The knife and stove where the actual transformation happens.

## 4. How It Works
```mermaid
flowchart LR
    F["1. Fetch: MAR <- PC; MDR <- Mem[MAR]; IR <- MDR; PC <- PC + 4"] --> D["2. Decode: CU reads opcode & reads Register File"]
    D --> E["3. Execute: ALU computes result or effective address"]
    E --> M["4. Memory / Writeback: Access RAM (if Load/Store) & update Register"]
    M --> I{"5. Interrupt Pending?"}
    I -- No --> F
    I -- Yes --> ISR["Save PC/Flags & Jump to ISR"]
    ISR --> F
```

### Key Registers
- **PC (Program Counter):** Holds the memory address of the *next* instruction to fetch.
- **IR (Instruction Register):** Holds the currently executing machine instruction.
- **MAR (Memory Address Register):** Holds the address sent to the address bus for a read/write.
- **MDR / MBR (Memory Data/Buffer Register):** Holds the data read from or written to memory.
- **PSW / Flags Register:** Stores condition codes (`Zero`, `Carry`, `Negative`, `Overflow`) and interrupt-enable/privilege bits.

### Control Unit Designs
- **Hardwired Control:** Combinational logic / FSM directly generates control signals from the opcode and step counter. Fast, used in RISC.
- **Microprogrammed Control:** Each machine instruction triggers a sequence of microinstructions stored in a fast **Control Memory (ROM)**. Flexible, used for complex CISC instructions.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Datapath** | The hardware components that store and transform data (registers, ALU, MUXes, buses). |
| **Control Unit (CU)** | Generates the timing and control signals (`RegWrite`, `MemRead`, `ALUSrc`) that steer the datapath. |
| **Von Neumann Architecture** | Shared memory and bus for both instructions and data (causes the von Neumann bottleneck). |
| **Harvard Architecture** | Physically separate memories and buses for instructions and data (used in L1 caches and microcontrollers). |
| **Micro-operation ($\mu\text{op}$)** | An elementary single-cycle register transfer (e.g., `MAR <- PC`). |
| **Interrupt Cycle** | Hardware check at the end of an instruction to save state and vector to an Interrupt Service Routine (ISR). |

## 6. Worked Example / Numerical

### Trace Micro-operations of `ADD R1, [0x2000]` (Single-Bus CPU)
Assume `PC = 0x1000`, instruction at `0x1000` is `ADD R1, [0x2000]` (4 bytes), and `Mem[0x2000] = 25`, `R1 = 10`.
1. **Fetch (T1–T3):**
   - `T1`: `MAR <- PC` (`0x1000`); `PC <- PC + 4` (`0x1004`)
   - `T2`: `MDR <- Mem[MAR]` (fetches `ADD R1, [0x2000]`)
   - `T3`: `IR <- MDR`
2. **Decode (T4):**
   - Control Unit decodes opcode `ADD`, destination `R1`, and memory operand address `0x2000`.
3. **Operand Fetch (T5–T6):**
   - `T5`: `MAR <- IR[addr]` (`0x2000`)
   - `T6`: `MDR <- Mem[MAR]` (`25`)
4. **Execute & Writeback (T7):**
   - `T7`: `Y <- R1` (`10`); `Z <- Y + MDR` (`10 + 25 = 35`); `R1 <- Z` (`35`), updating `Z/N/C/V` flags.

## 7. Advantages, Disadvantages & Trade-Offs
- **Hardwired vs. Microprogrammed Control:**
  - *Hardwired:* Single-cycle/high-frequency speed and low latency, but hard to modify or fix bugs post-silicon.
  - *Microprogrammed:* Easy to implement complex multi-cycle instructions and patch via microcode updates, but slower due to control-store lookup overhead.
- **Single-Bus vs. Multi-Bus Datapath:**
  - *Single-Bus:* Minimal wiring, but only one data transfer per cycle (requires temporary registers `Y` and `Z` around the ALU).
  - *Multi-Bus (3-bus):* Reads two source registers and writes one destination in a single cycle, essential for pipelined CPUs.

## 8. Comparison Table
| Architecture / Design | Memory / Bus Layout | Primary Advantage | Primary Limitation | Where Used |
| :--- | :--- | :--- | :--- | :--- |
| **Von Neumann** | Unified instruction + data memory | Flexible memory allocation | Von Neumann bottleneck (shared bus) | Main RAM in general-purpose PCs |
| **Harvard** | Separate instruction & data memories | Simultaneous instruction fetch + data access | Fixed partition between code and data | L1 I-Cache/D-Cache, DSPs, MCUs |
| **Hardwired CU** | Fixed combinational/FSM logic | Very fast (1 cycle decode) | Rigid; hard to patch | RISC CPUs (ARM, RISC-V) |
| **Microprogrammed CU** | Control ROM storing microcode | Handles complex CISC ops; patchable | Extra lookup latency & ROM area | Legacy CISC, complex x86 ops |

## 9. Real-World Usage
- **Modified Harvard in Modern CPUs:** Every modern Intel/AMD/ARM core uses **von Neumann** at L2/L3/DRAM (unified memory) and **Harvard** at L1 (split L1-I and L1-D caches) so instruction fetch never stalls data loads/stores.
- **x86 Microcode Updates:** Intel and AMD ship BIOS/OS microcode patches to fix CPU errata (or mitigate side-channel vulnerabilities) in the microprogrammed control store without replacing hardware.

## 10. Common Misconceptions
1. **"Modern CPUs are pure von Neumann."** False. Virtually all modern CPUs use a *Modified Harvard* architecture with split L1 instruction and data caches.
2. **"The PC holds the currently executing instruction."** False. The **IR** holds the current instruction; the **PC** holds the *address* of the next instruction.
3. **"Interrupts are checked continuously mid-instruction."** Usually false (except page faults/bus errors). External hardware interrupts (IRQ) are sampled at instruction boundaries so architectural state remains clean and resumable.

## 11. Quick Revision
- Instruction cycle: **Fetch $\to$ Decode $\to$ Execute $\to$ Memory/Writeback $\to$ Interrupt Check**.
- `PC` = next instruction address; `IR` = current instruction; `MAR` = memory address; `MDR` = memory data.
- **Von Neumann bottleneck:** CPU speed far exceeds memory bus bandwidth when instructions and data share one path.
- Hardwired CU = fast, rigid (RISC); Microprogrammed CU = flexible, patchable (complex CISC).
- **1-Minute Spoken Interview Answer:** "A CPU runs a continuous fetch–decode–execute–writeback loop. During fetch, the Program Counter is sent to the Memory Address Register to pull the next instruction into the Instruction Register while incrementing the PC. The Control Unit then decodes the opcode and drives the ALU and register file to execute the operation and write results back, checking for interrupts at instruction boundaries. Modern chips pair a unified von Neumann main memory with split Harvard L1 instruction and data caches to avoid the fetch-vs-data bus bottleneck."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Walk through the steps of the instruction fetch–decode–execute cycle.</summary>

- **Concise Answer:** In **Fetch**, the CPU reads the instruction at `PC` into `IR` and advances `PC`. In **Decode**, the Control Unit interprets the opcode and reads source registers. In **Execute/Writeback**, the ALU computes the result (or memory address), accesses memory if needed, and writes the result back to the destination register or memory.
- **Go Deeper:** At the end of the cycle, the CPU checks the interrupt request line; if an unmasked interrupt is pending, it saves `PC` and `PSW` onto the stack and loads the interrupt vector address into `PC`.
- **Likely Follow-Up:** What happens to `PC` during a branch/jump instruction? *Answer:* Fetch increments `PC` speculatively (`PC + 4`), and Execute overwrites `PC` with the branch target if the branch is taken.
- **Common Trap:** Saying the ALU decodes instructions. The **Control Unit** decodes instructions; the ALU only performs arithmetic/logic.
</details>

<details>
<summary>2. [Basic] What are the roles of PC, IR, MAR, and MDR?</summary>

- **Concise Answer:** `PC` holds the address of the next instruction; `IR` holds the fetched instruction word; `MAR` holds the target address for a memory read/write; `MDR` buffers the data transferred to or from memory.
- **Go Deeper:** `MAR` connects to the unidirectional address bus, while `MDR` connects to the bidirectional data bus.
- **Likely Follow-Up:** Which of these registers are programmer-visible? *Answer:* `PC` (read/modified via jumps/calls) is architecturally visible; `IR`, `MAR`, and `MDR` are internal microarchitectural registers invisible to assembly programmers.
- **Common Trap:** Confusing `MAR` (holds an *address*) with `MDR` (holds the *data* at that address).
</details>

<details>
<summary>3. [Basic] Compare Von Neumann and Harvard architectures.</summary>

- **Concise Answer:** Von Neumann uses a single shared memory and bus for both instructions and data, whereas Harvard uses physically separate memories and buses for instructions and data.
- **Go Deeper:** Harvard allows simultaneous instruction fetch and data read/write in the same cycle, eliminating structural contention, while von Neumann allows self-modifying code and flexible memory sharing between code and data.
- **Likely Follow-Up:** Which one does your laptop CPU use? *Answer:* Modified Harvard—split L1-I and L1-D caches feeding into a unified L2/L3 cache and main RAM.
- **Common Trap:** Saying Harvard is strictly faster in all cases; on embedded MCUs with fixed code/data sizes, unused instruction ROM cannot be repurposed as data RAM.
</details>

<details>
<summary>4. [Intermediate] What is the Von Neumann bottleneck and how do modern CPUs mitigate it?</summary>

- **Concise Answer:** It is the throughput limitation caused by sharing a single memory bus between instructions and data, compounded by the huge speed gap between CPU clock rates and DRAM latency. Modern CPUs mitigate it with split L1 caches, multi-level cache hierarchies, wide buses, prefetching, and branch prediction.
- **Go Deeper:** Even if an ALU can execute 4+ instructions per nanosecond, waiting 100 ns for DRAM would stall the core 99% of the time without caches keeping the working set on-chip.
- **Likely Follow-Up:** How do GPUs also deal with this? *Answer:* GPUs use massive multithreading (hiding memory latency by switching warps) plus high-bandwidth HBM memory.
- **Common Trap:** Describing the bottleneck as "CPUs only execute one instruction at a time" instead of the **memory bus bandwidth/latency** limit.
</details>

<details>
<summary>5. [Intermediate] Compare Hardwired Control Units and Microprogrammed Control Units.</summary>

- **Concise Answer:** A hardwired CU uses fixed combinational gates and state machines to generate control signals in one cycle, whereas a microprogrammed CU looks up sequences of microinstructions in a Control ROM.
- **Go Deeper:** Hardwired control is faster and smaller for simple fixed-length RISC instructions, while microprogrammed control simplifies implementing complex multi-cycle CISC instructions (like x86 `REP MOVSB` or `CPUID`) and allows post-silicon microcode patches.
- **Likely Follow-Up:** How do modern x86 CPUs get the best of both worlds? *Answer:* Common simple x86 instructions are decoded directly by hardwired decoders into $\mu\text{ops}$, while rare/complex instructions fall back to the microcode ROM sequencer.
- **Common Trap:** Claiming x86 CPUs are 100% microprogrammed—90%+ of common x86 instructions use fast hardwired decoders today.
</details>

<details>
<summary>6. [Intermediate] What is the difference between a single-cycle CPU and a multi-cycle CPU?</summary>

- **Concise Answer:** A single-cycle CPU executes every instruction in one long clock cycle (determined by the slowest instruction, like `Load`), whereas a multi-cycle CPU breaks execution into shorter uniform steps so fast instructions take fewer cycles and hardware units can be reused.
- **Go Deeper:** In a single-cycle CPU, you need separate instruction and data memories and multiple adders (PC+4, branch target, ALU) because nothing can be reused within the same cycle. Multi-cycle designs share one ALU and one memory across cycles, though pipelining later surpassed both.
- **Likely Follow-Up:** Why is single-cycle CPI = 1 not automatically faster than multi-cycle CPI = 4? *Answer:* Because the single-cycle clock period must be at least $4\times$–$5\times$ longer to accommodate the worst-case instruction!
- **Common Trap:** Assuming CPI = 1 always means maximum performance while ignoring clock period $T_{\text{clk}}$.
</details>

<details>
<summary>7. [Advanced] What happens inside the CPU during a precise exception or hardware interrupt?</summary>

- **Concise Answer:** The CPU completes instructions prior to the faulting/interrupted instruction, flushes any younger in-flight instructions, saves the faulting `PC` and `PSW` (to privileged registers like `EPC`/`Cause` or the kernel stack), switches to kernel mode, and jumps to the OS trap handler.
- **Go Deeper:** Supporting *precise exceptions* in an out-of-order CPU requires a Reorder Buffer (ROB) so architectural state is only committed in program order.
- **Likely Follow-Up:** What is the difference between a trap/exception and an external interrupt? *Answer:* Traps/exceptions (e.g., divide-by-zero, page fault, `syscall`) are synchronous with the instruction stream; external interrupts (timer, disk, NIC) are asynchronous.
- **Common Trap:** Thinking an interrupt handler runs in user mode or overwrites user registers without saving them.
</details>

<details>
<summary>8. [Advanced] Why do CPUs have a Flag/Status Register (PSW), and why do some RISC ISAs omit condition-code flags?</summary>

- **Concise Answer:** Condition-code flags (`Z, N, C, V`) record side-effects of arithmetic operations for subsequent conditional branches, but they create implicit data dependencies that complicate out-of-order execution. Some RISC ISAs (like RISC-V and MIPS) omit flag registers and instead compare registers directly inside branch instructions (`BEQ r1, r2, label`).
- **Go Deeper:** In x86/ARM, almost every arithmetic instruction writes to `EFLAGS`/`CPSR`, forcing the hardware to rename the flags register in superscalar cores; RISC-V avoids this bottleneck completely.
- **Likely Follow-Up:** How does RISC-V handle 64-bit+ multi-precision carry without a Carry flag? *Answer:* Using `SLTU` (Set Less Than Unsigned) to detect carry-out into a general-purpose register.
- **Common Trap:** Thinking flags are only used for `if/else` branches—they are also essential for multi-precision arithmetic (`ADC`, add-with-carry).
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A single-cycle CPU has stage latencies: Fetch = $200\text{ ps}$, Decode = $100\text{ ps}$, Execute = $250\text{ ps}$, Memory = $300\text{ ps}$, Writeback = $150\text{ ps}$. What is the minimum clock period?
   - **Solution:** Every instruction must fit in 1 cycle, bounded by the longest instruction (`Load` uses all 5 stages): $200 + 100 + 250 + 300 + 150 = \mathbf{1000\text{ ps}}$ ($1\text{ GHz}$).
2. **Problem:** List the register transfers for an unconditional `JMP 0x4000` instruction after it is already in `IR`.
   - **Solution:** `PC <- IR[target]` (`0x4000`).
3. **Problem:** Why must `MAR` be loaded before asserting `MemRead`?
   - **Solution:** Memory needs a stable address on the address bus before the read strobe samples the array and places data onto the data bus (`MDR`).

## 14. Further Reading
- [Patterson & Hennessy — Computer Organization and Design](https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6)
- [MIT 6.004 — Building the Beta CPU](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/)
- [Nand2Tetris — Computer Architecture](https://www.nand2tetris.org/course)

---
**Navigation:** [Previous: Combinational and Sequential Circuits Overview](./02-combinational-and-sequential-circuits-overview.md) | [Module Index](./README.md) | [Next: Instruction Formats and Addressing Modes](./04-instruction-formats-and-addressing-modes.md)
