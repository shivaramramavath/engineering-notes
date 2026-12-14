# Computer Organization and Architecture (COA) Interview Question Bank

> **Target Count:** 66 graded `<details>` Q&As + 30 rapid-fire one-liners | **Editorial Importance:** Core / Common / Advanced

## 1. How to Structure Your Answer
1. **Direct Answer First:** State the definition, formula, or outcome in 1–2 sentences.
2. **Mechanism:** Explain how the hardware works internally (e.g., pipeline stages, MESI transitions, bit fields) or give a concrete example.
3. **Trade-Offs ("It Depends"):** Name the deciding factors (latency vs. throughput, area vs. power, hit rate vs. comparator delay) and edge cases.

## 2. Rapid-Fire One-Liners
| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 1 | Why is two's complement universal for signed integers? | Single zero representation and identical hardware adder for addition and subtraction. |
| 2 | How is signed overflow detected in hardware? | When carry-in to the MSB differs from carry-out of the MSB ($C_{\text{in, MSB}} \oplus C_{\text{out, MSB}} = 1$). |
| 3 | What is the IEEE 754 `binary32` bit split? | 1 sign bit, 8 biased exponent bits (bias 127), 23 mantissa bits. |
| 4 | Which two logic gates are functionally complete (universal)? | `NAND` and `NOR`. |
| 5 | Why are K-Maps labeled in Gray code? | Adjacent cells must differ by exactly 1 variable to apply $XY + X\overline{Y} = X$. |
| 6 | Difference between a latch and a flip-flop? | A latch is level-sensitive; a flip-flop is edge-triggered. |
| 7 | Can slowing the clock fix a hold-time violation? | No—hold time is checked on the same clock edge and is independent of clock period. |
| 8 | What do `PC` and `IR` hold? | `PC` holds the *next* instruction's address; `IR` holds the *current* instruction word. |
| 9 | Why do modern CPUs use Modified Harvard architecture? | Split L1-I and L1-D caches eliminate fetch-vs-data structural hazards while keeping unified main RAM. |
| 10 | Which addressing mode enables Position-Independent Code (ASLR)? | PC-Relative (`RIP`-relative) addressing. |
| 11 | What defines a Load-Store ISA? | Only `LOAD`/`STORE` access memory; all ALU instructions operate strictly on registers. |
| 12 | How do modern x86 CPUs execute CISC instructions fast? | They decode variable-length x86 instructions into fixed-width RISC-like $\mu\text{ops}$. |
| 13 | What are the 5 classic RISC pipeline stages? | `IF` (Fetch), `ID` (Decode), `EX` (Execute), `MEM` (Memory), `WB` (Writeback). |
| 14 | Which RAW hazard still stalls a 5-stage pipeline even with forwarding? | A 1-cycle load-use hazard (`LW` followed immediately by a consumer). |
| 15 | How are WAR and WAW false dependencies eliminated? | Hardware **Register Renaming** onto a larger Physical Register File. |
| 16 | Why does a 2-bit branch predictor beat a 1-bit predictor? | It requires two consecutive mispredictions to flip, avoiding double misses on loops. |
| 17 | What are the 3 Cs of cache misses? | Compulsory (cold), Capacity (too small), and Conflict (set collision). |
| 18 | Write the AMAT formula for a 1-level cache. | $\text{AMAT} = \text{Hit Time} + \text{Miss Rate} \times \text{Miss Penalty}$. |
| 19 | What is a VIPT L1 cache? | Virtually Indexed, Physically Tagged—overlaps L1 set indexing with TLB translation. |
| 20 | Which write policy uses a Dirty Bit? | **Write-Back** (defers memory write until cache line eviction). |
| 21 | Difference between a TLB miss and a Page Fault? | TLB miss triggers a hardware page walk in RAM; Page Fault traps to the OS kernel. |
| 22 | How do ASID/PCID bits speed up context switches? | They tag TLB entries by process so the TLB doesn't have to be flushed on switch. |
| 23 | Why must MMIO pages be marked uncacheable? | So CPU reads/writes hit live hardware device registers instead of stale cache lines. |
| 24 | What does an IOMMU do? | Translates device DMA addresses and isolates peripherals from unauthorized RAM access. |
| 25 | State the Iron Law of Processor Performance. | $\text{CPU Time} = \text{IC} \times \text{CPI} \times T_{\text{clk}}$. |
| 26 | What is Amdahl's Law maximum speedup ceiling? | $S_{\max} = \frac{1}{1 - f}$ where $f$ is the improved fraction. |
| 27 | Why did clock-speed (GHz) scaling stall around 2004? | Dennard scaling ended, hitting the thermal Power Wall ($P \propto CV^2f$). |
| 28 | What do the 4 letters in MESI stand for? | Modified, Exclusive, Shared, Invalid. |
| 29 | What causes False Sharing? | Two cores writing *different* variables that share the *same* 64-byte cache line. |
| 30 | Difference between Cache Coherence and Memory Consistency? | Coherence orders accesses to *one* address; Consistency orders accesses across *multiple* addresses. |

---

## 3. Questions by Topic & Difficulty

### Topic 1: Number Systems & Data Representation
<details>
<summary>1. [Basic] Why is two's complement preferred over sign-magnitude and 1's complement?</summary>

- **Concise Answer:** Two's complement has only one encoding for zero and lets a single binary adder circuit perform both addition and subtraction without checking signs first.
- **Go Deeper:** In $n$-bit two's complement, the MSB has weight $-2^{n-1}$, so `A - B` is simply `A + (~B + 1)`. Sign-magnitude and 1's complement both suffer from `+0` and `-0`.
- **Likely Follow-Up:** What is the range of 8-bit two's complement? *Answer:* $[-128, +127]$.
- **Common Trap:** Claiming two's complement uses fewer bits—it still uses $n$ bits, just with negative MSB weight.
</details>

<details>
<summary>2. [Basic] Convert $-18$ to 8-bit two's complement and check for overflow when adding $+120 + 20$ in 8-bit signed.</summary>

- **Concise Answer:** $+18 = \texttt{00010010}_2 \implies \sim + 1 = \texttt{11101110}_2$. Adding $120 + 20 = 140 > 127$ causes signed overflow because two positives yield a negative (`10001100` $= -116$).
- **Go Deeper:** Hardware checks $C_{\text{in, MSB}} \oplus C_{\text{out, MSB}} = 1$ to set the Overflow Flag (`OF`).
- **Likely Follow-Up:** What is `CF` (Carry Flag) in `120 + 20`? *Answer:* `CF = 0` (no *unsigned* overflow since $140 \le 255$), proving `CF` cannot detect signed overflow!
- **Common Trap:** Using `CF` instead of `OF` for signed overflow.
</details>

<details>
<summary>3. [Intermediate] Why is `0.1 + 0.2 != 0.3` in IEEE 754 floating point?</summary>

- **Concise Answer:** `0.1` and `0.2` are infinite repeating fractions in base 2, so they must be rounded to 24 (float) or 53 (double) mantissa bits, and the sum of the rounded values differs slightly from `0.3`.
- **Go Deeper:** Only dyadic rationals ($k / 2^m$) are exact in binary floating point. Financial code uses integer cents or `DECIMAL` types.
- **Likely Follow-Up:** What does `NaN == NaN` evaluate to? *Answer:* `false` (always use `isnan()`).
- **Common Trap:** Comparing floats with a fixed `1e-9` epsilon regardless of magnitude.
</details>

<details>
<summary>4. [Intermediate] What is the purpose of the biased exponent in IEEE 754?</summary>

- **Concise Answer:** Adding a bias (127 for 32-bit, 1023 for 64-bit) stores exponents as unsigned integers so positive floats can be compared lexicographically as unsigned integers.
- **Go Deeper:** $+0.0$ becomes all-zeros (`0x00000000`), matching integer zero.
- **Likely Follow-Up:** What does $E=0, M \neq 0$ represent? *Answer:* Subnormal numbers (gradual underflow with implicit `0.`).
- **Common Trap:** Thinking $E=0$ has implicit `1.` and true exponent $-127$.
</details>

<details>
<summary>5. [Advanced] Why does floating-point addition violate associativity: `(a + b) + c != a + (b + c)`?</summary>

- **Concise Answer:** Each operation rounds to finite mantissa precision; aligning exponents with a much larger number discards the lower bits of smaller operands.
- **Go Deeper:** `(1e20 + -1e20) + 1.0 = 1.0`, whereas `1e20 + (-1e20 + 1.0) = 0.0`.
- **Likely Follow-Up:** How does this affect parallel GPU/OpenMP reductions? *Answer:* Non-deterministic sums across thread schedules unless Kahan summation or fixed trees are used.
- **Common Trap:** Assuming `-ffast-math` is safe for numerically sensitive algorithms.
</details>

### Topic 2: Boolean Algebra & Logic Gates
<details>
<summary>6. [Basic] Why are NAND and NOR called universal gates, and which is preferred in CMOS?</summary>

- **Concise Answer:** Either `NAND` alone or `NOR` alone can implement `NOT`, `AND`, `OR`, and any Boolean function. `NAND` is preferred in CMOS because NMOS transistors in series switch faster than PMOS transistors in series (`NOR`).
- **Go Deeper:** A 2-input CMOS `NAND` takes 4 transistors, whereas `AND` takes 6 (`NAND` + `NOT`).
- **Likely Follow-Up:** How do you build `NOT(A)` from `NAND`? *Answer:* `NAND(A, A)`.
- **Common Trap:** Claiming `XOR` is universal.
</details>

<details>
<summary>7. [Basic] State De Morgan's Laws and show how they convert SOP to NAND-NAND logic.</summary>

- **Concise Answer:** $\overline{A \cdot B} = \overline{A} + \overline{B}$ and $\overline{A + B} = \overline{A} \cdot \overline{B}$. Double-negating $AB + CD$ gives $\overline{\overline{AB} \cdot \overline{CD}}$, which is 3 `NAND` gates.
- **Go Deeper:** This eliminates slow non-inverting `AND`/`OR` stages in VLSI synthesis.
- **Likely Follow-Up:** How many Boolean functions exist for $n$ variables? *Answer:* $2^{2^n}$.
- **Common Trap:** Forgetting to flip `+` to `·` when breaking the bar.
</details>

<details>
<summary>8. [Intermediate] Why do Karnaugh Maps use Gray code (`00, 01, 11, 10`)?</summary>

- **Concise Answer:** Gray code ensures every adjacent cell (including wrap-around edges) differs by exactly 1 variable, enabling algebraic elimination $XY + X\overline{Y} = X$.
- **Go Deeper:** K-Map groups must always be rectangular powers of 2 ($1, 2, 4, 8$).
- **Likely Follow-Up:** How are "don't-care" (`X`) cells used? *Answer:* Treated as `1` only if they enlarge a group of actual `1`s.
- **Common Trap:** Grouping 3 or 6 cells in a K-Map.
</details>

<details>
<summary>9. [Intermediate] What is a static-1 hazard (glitch) and how do you fix it?</summary>

- **Concise Answer:** A brief `0` dip when an input flips between two adjacent K-Map product terms with unequal path delays; fixed by adding a redundant consensus term bridging both groups.
- **Go Deeper:** Example: $AB + \overline{A}C$ glitches when $B=C=1$ and $A: 1 \to 0$; adding $BC$ eliminates the glitch.
- **Likely Follow-Up:** When are glitches harmless? *Answer:* On synchronous data lines that settle before the clock edge.
- **Common Trap:** Removing redundant consensus terms on asynchronous reset/enable lines.
</details>

<details>
<summary>10. [Advanced] Why do EDA tools use Espresso/Quine–McCluskey instead of K-Maps?</summary>

- **Concise Answer:** K-Maps fail visually beyond 5–6 variables, whereas Quine–McCluskey (exact, NP-hard) and Espresso (fast heuristic) scale algorithmically to large multi-output circuits.
- **Go Deeper:** Espresso iteratively expands, reduces, and covers prime implicants in polynomial time.
- **Likely Follow-Up:** What is an Essential Prime Implicant? *Answer:* A prime implicant covering at least one minterm covered by no other prime implicant.
- **Common Trap:** Claiming Quine–McCluskey runs in polynomial time for 100 variables.
</details>

### Topic 3: Combinational & Sequential Circuits
<details>
<summary>11. [Basic] Compare Combinational and Sequential circuits.</summary>

- **Concise Answer:** Combinational circuits are memoryless ($Y = f(X)$: adders, MUXes, decoders); sequential circuits have state-holding flip-flops and a clock ($Y = f(X, Q)$: registers, counters, FSMs).
- **Go Deeper:** Combinational circuits must be acyclic DAGs; sequential circuits use feedback through clocked registers.
- **Likely Follow-Up:** How can an $8:1$ MUX implement any 3-variable Boolean function? *Answer:* Put the 3 variables on select lines and wire the truth table's `0/1` outputs to the 8 data inputs.
- **Common Trap:** Confusing a Decoder ($n \to 2^n$) with an Encoder ($2^n \to n$).
</details>

<details>
<summary>12. [Basic] Compare Mealy and Moore Finite State Machines.</summary>

- **Concise Answer:** Moore outputs depend only on current state (glitch-free, 1 cycle latency); Mealy outputs depend on current state *and* current inputs (often fewer states, responds same-cycle).
- **Go Deeper:** Every Mealy machine can be converted to a Moore machine by splitting states.
- **Likely Follow-Up:** Which is safer for external control signals? *Answer:* Moore, because outputs only change on clock edges.
- **Common Trap:** Thinking Moore machines ignore inputs—inputs drive state transitions.
</details>

<details>
<summary>13. [Intermediate] Why can lowering clock frequency fix a setup violation but NOT a hold violation?</summary>

- **Concise Answer:** Setup time checks $T_{\text{clk}} \ge t_{c\text{-}q} + t_{\text{comb, max}} + t_{\text{setup}}$ (depends on $T_{\text{clk}}$), whereas hold time checks $t_{c\text{-}q} + t_{\text{comb, min}} \ge t_{\text{hold}}$ on the *same* clock edge (independent of $T_{\text{clk}}$).
- **Go Deeper:** Hold violations are fixed by inserting delay buffers on the fast combinational path.
- **Likely Follow-Up:** What is metastability? *Answer:* Indeterminate voltage when setup/hold is violated, mitigated with a 2-FF synchronizer.
- **Common Trap:** Answering "slow down the clock" for hold violations.
</details>

<details>
<summary>14. [Intermediate] How does a Carry-Lookahead Adder (CLA) achieve $O(\log n)$ delay?</summary>

- **Concise Answer:** It computes carries in parallel using Generate ($G_i = A_i B_i$) and Propagate ($P_i = A_i \oplus B_i$) signals instead of waiting $O(n)$ cycles for carry ripple.
- **Go Deeper:** 64-bit adders use hierarchical 4-bit CLA blocks or Kogge–Stone prefix trees to limit gate fan-in.
- **Likely Follow-Up:** What is the cost of CLA? *Answer:* Higher gate count, area, and power.
- **Common Trap:** Claiming CLA has $O(1)$ constant delay for arbitrary $n$-bit widths.
</details>

<details>
<summary>15. [Advanced] How does a 2-FF synchronizer handle Clock Domain Crossing (CDC), and what is its limit?</summary>

- **Concise Answer:** Two back-to-back flip-flops in the destination clock domain give the first flip-flop a full clock cycle to resolve metastability before the second samples it, raising MTBF exponentially.
- **Go Deeper:** Never use independent 2-FF synchronizers on multi-bit buses—use Gray code (for counters) or an async FIFO.
- **Likely Follow-Up:** Does 2-FF eliminate metastability 100%? *Answer:* No, it only makes failure probability negligibly small.
- **Common Trap:** Synchronizing a multi-bit binary counter directly with parallel 2-FFs.
</details>

### Topic 4: CPU Organisation & Instruction Cycle
<details>
<summary>16. [Basic] Explain the roles of PC, IR, MAR, and MDR in the instruction cycle.</summary>

- **Concise Answer:** `PC` holds the next instruction address; `IR` holds the current instruction; `MAR` holds the memory address being accessed; `MDR` buffers the data read from or written to memory.
- **Go Deeper:** Cycle: Fetch (`MAR<-PC`, `MDR<-Mem`, `IR<-MDR`, `PC+=4`) $\to$ Decode $\to$ Execute $\to$ Memory/Writeback $\to$ Interrupt Check.
- **Likely Follow-Up:** Which of these is programmer-visible? *Answer:* `PC` only; `IR`, `MAR`, `MDR` are internal.
- **Common Trap:** Confusing `MAR` (address) with `MDR` (data).
</details>

<details>
<summary>17. [Basic] Compare Von Neumann and Harvard architectures.</summary>

- **Concise Answer:** Von Neumann shares one memory/bus for instructions and data (causing the von Neumann bottleneck); Harvard separates instruction and data memories/buses for simultaneous access.
- **Go Deeper:** Modern CPUs use **Modified Harvard**: split L1-I/L1-D caches backed by unified L2/L3/DRAM.
- **Likely Follow-Up:** Why can't pure Harvard easily run self-modifying code or JITs without extra steps? *Answer:* Instruction memory cannot be written as data without cache-coherence/icache-flush instructions (`FENCE.I`).
- **Common Trap:** Saying modern x86/ARM laptops are pure von Neumann.
</details>

<details>
<summary>18. [Intermediate] Compare Hardwired vs. Microprogrammed Control Units.</summary>

- **Concise Answer:** Hardwired CUs use fixed combinational/FSM logic (1-cycle fast, rigid); Microprogrammed CUs execute microinstructions from a Control ROM (slower, handles complex CISC ops, patchable via microcode updates).
- **Go Deeper:** Modern x86 uses hardwired decoders for common instructions and falls back to microcode ROM for rare/complex ones (`CPUID`, `REP MOVSB`).
- **Likely Follow-Up:** Why do vendors ship CPU microcode updates? *Answer:* To patch silicon errata or mitigate security bugs post-manufacturing.
- **Common Trap:** Assuming modern x86 is 100% microprogrammed.
</details>

<details>
<summary>19. [Intermediate] Why is a single-cycle CPU ($\text{CPI}=1$) slower than a multi-cycle or pipelined CPU?</summary>

- **Concise Answer:** Its clock period must be long enough for the slowest instruction (`LOAD`), wasting time on fast instructions (`ADD`) and forcing duplicated adders/memories.
- **Go Deeper:** Pipelining keeps $\text{CPI} \approx 1$ while cutting $T_{\text{clk}}$ by $k\times$.
- **Likely Follow-Up:** What is the critical path in a single-cycle RISC CPU? *Answer:* `IF (I-Mem) -> ID (RegRead) -> EX (ALU) -> MEM (D-Mem) -> WB (RegWrite)`.
- **Common Trap:** Equating $\text{CPI}=1$ with peak performance while ignoring $T_{\text{clk}}$.
</details>

<details>
<summary>20. [Advanced] How does an Out-of-Order CPU guarantee Precise Exceptions?</summary>

- **Concise Answer:** The **Reorder Buffer (ROB)** holds completed results out-of-order and commits them to architectural registers/memory strictly in program order; on an exception, all younger speculative entries in the ROB are flushed.
- **Go Deeper:** `STORE`s sit in a Store Buffer and only write to L1-D when retiring at the head of the ROB.
- **Likely Follow-Up:** Difference between an exception/trap and an interrupt? *Answer:* Exceptions are synchronous with instructions (page fault, divide-by-zero); interrupts are asynchronous external hardware signals (NIC, timer).
- **Common Trap:** Thinking instructions commit out of order in an OoO CPU.
</details>

### Topic 5: Instruction Formats & Addressing Modes
<details>
<summary>21. [Basic] Compare Immediate, Direct, and Register Indirect addressing.</summary>

- **Concise Answer:** Immediate puts the constant in the instruction (`0` mem reads); Direct puts the memory address in the instruction (`1` mem read); Register Indirect puts a pointer in a register (`Mem[Reg[R]]`, `1` mem read).
- **Go Deeper:** Register Indirect maps directly to C pointer dereference (`*p`).
- **Likely Follow-Up:** Which mode maps to `p->field`? *Answer:* Base + Displacement (`offset(Reg)`).
- **Common Trap:** Confusing Immediate with Direct.
</details>

<details>
<summary>22. [Basic] Why is PC-Relative addressing essential for modern OS security (ASLR)?</summary>

- **Concise Answer:** Computing `EA = PC + offset` keeps branches and nearby globals valid regardless of where the OS loads a binary or shared library in virtual memory (Position-Independent Code).
- **Go Deeper:** ASLR randomizes base addresses on every run to thwart ROP/memory-corruption exploits.
- **Likely Follow-Up:** How is `RIP`-relative used in x86-64? *Answer:* Accessing global/static variables relative to the next instruction pointer.
- **Common Trap:** Thinking PC-relative only works for `if/else` branches and not data globals.
</details>

<details>
<summary>23. [Intermediate] Compare 3-address, 2-address, and 0-address (stack) instruction formats.</summary>

- **Concise Answer:** 3-address (`ADD R1, R2, R3`) minimizes instruction count; 2-address (`ADD R1, R2`) overwrites a source; 0-address (`PUSH/ADD`) gives tiny instructions for VMs (JVM, Wasm) at the cost of higher instruction count.
- **Go Deeper:** JIT compilers translate 0-address stack bytecode into host 2/3-address register machine code at runtime.
- **Likely Follow-Up:** Why does x86 use 2-address? *Answer:* Variable-length code density without needing 3 register specifiers.
- **Common Trap:** Assuming 0-address stack VMs have no hardware registers underneath.
</details>

<details>
<summary>24. [Intermediate] How does Scaled-Index addressing (`[Base + Index*Scale + Disp]`) accelerate array loops?</summary>

- **Concise Answer:** It computes `arr[i].field` in a single hardware AGU step where `Scale` $\in \{1, 2, 4, 8\}$ is a hardwired bit shift, avoiding a separate shift instruction.
- **Go Deeper:** RISC ISAs execute `SLLI` + `ADD` + `LW` (or rely on pointer-increment strength reduction by the compiler).
- **Likely Follow-Up:** Why are valid scales only powers of 2? *Answer:* Multiplication by $1, 2, 4, 8$ is a zero-gate-delay bit shift.
- **Common Trap:** Thinking `Scale` can be `3` or `6`.
</details>

<details>
<summary>25. [Advanced] What is memory alignment and what is a "split lock" penalty?</summary>

- **Concise Answer:** An $n$-byte access is aligned if `addr % n == 0`. Unaligned accesses crossing a 64-byte cache line require two cache lookups, and an unaligned atomic (`LOCK CMPXCHG`) across a cache-line boundary triggers a system-wide bus lock ("split lock") stalling all cores.
- **Go Deeper:** Modern Linux kernels can even trap or rate-limit user-space split locks (`split_lock_detect`) to prevent DoS.
- **Likely Follow-Up:** Why do C structs have padding bytes? *Answer:* Compilers pad fields to natural alignment boundaries so every field is fetched in 1 memory access.
- **Common Trap:** Assuming unaligned access on x86 is always free.
</details>

### Topic 6: RISC vs CISC
<details>
<summary>26. [Basic] What are the defining traits of RISC vs. CISC?</summary>

- **Concise Answer:** RISC uses fixed-length instructions, a Load-Store memory model, 32+ registers, and hardwired decode; CISC uses variable-length instructions and allows ALU ops directly on memory.
- **Go Deeper:** Fixed-length 32-bit RISC instructions allow 6–8 wide parallel decoding at low power.
- **Likely Follow-Up:** Name three RISC ISAs. *Answer:* ARM, RISC-V, MIPS (also PowerPC, SPARC).
- **Common Trap:** Saying "RISC has fewer total instructions"—modern ARMv9 has hundreds of SIMD/crypto opcodes.
</details>

<details>
<summary>27. [Intermediate] How do modern x86 CPUs bridge the CISC-vs-RISC gap?</summary>

- **Concise Answer:** Complex x86 decoders translate variable-length instructions into fixed-width RISC-like $\mu\text{ops}$, store them in a $\mu\text{op}$ cache, and execute them on an out-of-order RISC-style backend.
- **Go Deeper:** On a $\mu\text{op}$-cache hit, the power-hungry x86 length-decoder is bypassed completely.
- **Likely Follow-Up:** Why do ARM64 chips (like Apple M-series) still have a front-end power advantage? *Answer:* Fixed 32-bit instructions make 8-wide decoding trivial without needing a huge $\mu\text{op}$ cache.
- **Common Trap:** Thinking x86 executes CISC instructions natively without $\mu\text{op}$ cracking.
</details>

<details>
<summary>28. [Intermediate] What are compressed RISC extensions (ARM Thumb-2, RISC-V `C`)?</summary>

- **Concise Answer:** They provide 16-bit encodings for the most common instructions alongside 32-bit instructions, achieving CISC-like code density and better I-cache hit rates without sacrificing load-store execution.
- **Go Deeper:** RISC-V `C` only allows 16-bit and 32-bit lengths (2 LSBs != `11`), keeping decoding much simpler than x86's 1–15 bytes.
- **Likely Follow-Up:** Do compressed instructions execute slower? *Answer:* No—they expand 1:1 in decode.
- **Common Trap:** Confusing Thumb-2 with a slow legacy mode switch.
</details>

<details>
<summary>29. [Intermediate] Compare RISC vs. CISC using the Iron Law ($\text{IC} \times \text{CPI} \times T_{\text{clk}}$).</summary>

- **Concise Answer:** CISC targets lower Instruction Count ($\text{IC}$) via rich instructions, risking higher $\text{CPI}$/decode complexity; RISC targets lower $\text{CPI}$ and $T_{\text{clk}}$, accepting slightly higher $\text{IC}$.
- **Go Deeper:** Compiler optimizations + pipelining made RISC's lower $\text{CPI}$ dominate unpipelined CISC; today both achieve high IPC.
- **Likely Follow-Up:** Why did early RISC need 32+ registers? *Answer:* To keep operands in registers under a Load-Store model.
- **Common Trap:** Assuming lower $\text{IC}$ automatically means faster runtime.
</details>

<details>
<summary>30. [Advanced] Why do compilers avoid legacy microcoded CISC instructions (like x86 `LOOP` or `ENTER`)?</summary>

- **Concise Answer:** Legacy microcoded instructions invoke the microcode ROM sequencer, emitting multiple $\mu\text{ops}$ with higher latency and poorer OoO scheduling than two simple hardwired instructions (`DEC` + `JNZ`).
- **Go Deeper:** Exceptions exist when Intel/AMD specifically optimize microcode for bulk ops like `REP MOVSB` (ERMSB/FSRM).
- **Likely Follow-Up:** What is macro-op fusion? *Answer:* Combining `CMP` + `JCC` into a single internal $\mu\text{op}$ in the decoder.
- **Common Trap:** Assuming fewer assembly lines always run faster.
</details>

### Topic 7: Pipelining & Hazards
<details>
<summary>31. [Basic] What are the three pipeline hazards and their primary hardware fixes?</summary>

- **Concise Answer:** **Structural** (resource conflict $\to$ split L1-I/D caches), **Data** (RAW $\to$ forwarding + 1-cycle load-use stall; WAR/WAW $\to$ register renaming), and **Control** (branches $\to$ dynamic branch prediction + BTB).
- **Go Deeper:** Without split L1 caches, `IF` and `MEM` collide on every `LOAD`/`STORE`.
- **Likely Follow-Up:** Does pipelining reduce single-instruction latency? *Answer:* No—it increases *throughput* while slightly increasing single-instruction latency due to register overhead.
- **Common Trap:** Claiming pipelining makes individual instructions execute faster.
</details>

<details>
<summary>32. [Basic] Why can't data forwarding eliminate a load-use stall in a 5-stage pipeline?</summary>

- **Concise Answer:** `LOAD` data only arrives at the end of `MEM`, which is *after* the immediately following instruction's `EX` stage has already begun; forwarding cannot go backward in time, forcing a 1-cycle stall.
- **Go Deeper:** A compiler can fill that slot with an independent instruction (`instruction scheduling`).
- **Likely Follow-Up:** How is a load-use hazard detected? *Answer:* Hazard detection unit checks `ID/EX.MemRead && (ID/EX.Rt == IF/ID.Rs1 || Rt == Rs2)`.
- **Common Trap:** Saying forwarding eliminates *all* RAW hazards.
</details>

<details>
<summary>33. [Intermediate] Distinguish RAW, WAR, and WAW dependencies.</summary>

- **Concise Answer:** **RAW** is a true producer-consumer data dependency; **WAR** and **WAW** are false name dependencies caused by reusing the same architectural register name in out-of-order execution.
- **Go Deeper:** Register Renaming eliminates WAR and WAW completely; only RAW requires waiting for actual data.
- **Likely Follow-Up:** Why can't WAR/WAW happen in a strict in-order 5-stage pipeline? *Answer:* Reads always occur in `ID` and writes in `WB`.
- **Common Trap:** Thinking forwarding fixes WAR/WAW.
</details>

<details>
<summary>34. [Intermediate] What determines the branch misprediction penalty, and why do deeper pipelines suffer more?</summary>

- **Concise Answer:** The branch misprediction penalty equals the number of pipeline stages between instruction fetch (`IF`) and the stage where the branch outcome and target are resolved (typically `EX` or later), because all speculatively fetched instructions behind the branch must be flushed.
- **Go Deeper:** In a 5-stage pipeline resolving branches in `EX`, the penalty is ~2 cycles. In a 14–20 stage out-of-order CPU, mispredictions flush dozens of in-flight $\mu\text{ops}$ and cost 15–20 cycles. High-accuracy predictors (e.g., TAGE) and Branch Target Buffers (BTBs) are therefore critical in deep pipelines.
- **Likely Follow-Up:** What is the difference between a Branch History Table (BHT) and a Branch Target Buffer (BTB)? *Answer:* BHT predicts *taken vs. not-taken* direction; BTB caches the *target PC* so fetch can redirect in `IF`.
- **Common Trap:** Assuming a deeper pipeline always improves performance without factoring in the larger branch misprediction penalty.
</details>

<details>
<summary>35. [Advanced] Compare Scoreboarding and Tomasulo's Algorithm for dynamic instruction scheduling.</summary>

- **Concise Answer:** Both enable out-of-order execution, but **Scoreboarding** stalls on WAR/WAW hazards and writes directly to architectural registers, whereas **Tomasulo's Algorithm** uses **Reservation Stations** and the **Common Data Bus (CDB)** to perform hardware register renaming and eliminate WAR/WAW stalls.
- **Go Deeper:** In Tomasulo's, instructions read available operands or record the *tag* of the producing Reservation Station; when a functional unit finishes, it broadcasts `(tag, value)` on the CDB so all waiting stations and registers update simultaneously.
- **Likely Follow-Up:** What is the main limitation of basic Tomasulo's without a Reorder Buffer? *Answer:* Imprecise exceptions—an older instruction can trap after a younger instruction has already committed to registers/memory.
- **Common Trap:** Thinking Tomasulo's eliminates RAW dependencies—no technique can eliminate true RAW data dependencies.
</details>

<details>
<summary>36. [Advanced] How does a Reorder Buffer (ROB) enable speculative execution with precise exceptions?</summary>

- **Concise Answer:** The ROB holds instructions in original program order after out-of-order execution completes, updating architectural registers and memory **only at in-order commit**; if an older instruction faults or mispredicts, all younger ROB entries are cleanly squashed.
- **Go Deeper:** Exceptions are flagged in the ROB entry when detected, not raised immediately. Only when that instruction reaches the ROB head does the CPU trap, guaranteeing that all older instructions have committed and zero younger instructions have modified architectural state.
- **Likely Follow-Up:** How do speculative stores avoid corrupting memory before commit? *Answer:* They sit in a **Store Buffer** and only drain to L1-D cache upon ROB commit.
- **Common Trap:** Confusing out-of-order *execution/completion* with out-of-order *commit* (retirement is always strictly in-order).
</details>

<details>
<summary>37. [Intermediate] Compare Superscalar and VLIW (Very Long Instruction Word) architectures.</summary>

- **Concise Answer:** **Superscalar** processors dynamically discover and schedule independent instructions at runtime using complex hardware (renaming, ROB, wakeup/select), whereas **VLIW** packs multiple independent operations into one wide instruction word and relies on the **compiler** to schedule them statically.
- **Go Deeper:** VLIW saves die area and power by removing dynamic scheduling hardware, making it popular in DSPs, but suffers from code bloat (`NOP` padding) and poor binary compatibility across microarchitectures.
- **Likely Follow-Up:** Why did Intel's Itanium (EPIC/VLIW) struggle in general-purpose computing? *Answer:* Unpredictable memory latencies (cache misses) and pointer aliasing limit static compiler scheduling compared to dynamic OoO superscalar CPUs.
- **Common Trap:** Saying superscalar CPUs execute only one instruction per cycle with a faster clock—they fetch, issue, and retire *multiple* instructions per cycle ($\text{IPC} > 1$).
</details>

<details>
<summary>38. [Intermediate] How does Simultaneous Multithreading (SMT / Hyper-Threading) improve throughput without adding execution units?</summary>

- **Concise Answer:** SMT duplicates architectural state (PC, architectural registers, APIC) for two hardware threads on one physical core so that when one thread stalls (e.g., on an L3 miss or branch misprediction), the core's idle execution ports can issue $\mu\text{ops}$ from the other thread.
- **Go Deeper:** SMT typically yields a 15–30% throughput gain for ~5% die area cost, but both threads contend for shared L1/L2 caches, TLBs, branch predictors, and execution ports.
- **Likely Follow-Up:** When can SMT *hurt* single-thread latency or throughput? *Answer:* When two cache-heavy threads thrash each other's L1/L2 working sets or saturate the same execution ports (e.g., dense SIMD/AVX workloads).
- **Common Trap:** Treating 2 SMT threads as equal to 2 physical cores—they share one set of ALUs and caches.
</details>

### Topic 8: Memory Hierarchy & Cache
<details>
<summary>39. [Basic] Distinguish temporal locality and spatial locality, and how caches exploit each.</summary>

- **Concise Answer:** **Temporal locality** means recently accessed addresses are likely to be accessed again soon (exploited by keeping data in fast upper cache levels); **spatial locality** means nearby addresses are likely to be accessed soon (exploited by fetching whole multi-byte **cache lines**, typically 64 bytes).
- **Go Deeper:** Loop counters and hot functions exhibit temporal locality; sequential array scans and instruction fetches exhibit spatial locality.
- **Likely Follow-Up:** What happens if cache line size is made too large (e.g., 4 KB)? *Answer:* Fewer lines fit in the cache (raising conflict/capacity misses), and miss penalties rise due to transferring unused bytes (cache pollution).
- **Common Trap:** Confusing spatial locality with prefetching alone—even without a hardware prefetcher, a 64-byte cache line exploits spatial locality on every miss.
</details>

<details>
<summary>40. [Intermediate] Compare Direct-Mapped, Set-Associative, and Fully Associative caches.</summary>

- **Concise Answer:** A **direct-mapped** cache maps each address to 1 fixed line (fastest hit, high conflict misses); a **fully associative** cache allows any line anywhere (zero conflict misses, expensive parallel tag comparators); a **$k$-way set-associative** cache maps each address to a set of $k$ lines, balancing hit time, area, and conflict rate.
- **Go Deeper:** A 32 KB, 8-way set-associative cache with 64-byte lines has $32768 / (8 \times 64) = 64$ sets (6 index bits, 6 offset bits, remaining upper bits as tag).
- **Likely Follow-Up:** Why are L1 caches typically 4- to 8-way rather than 64-way associative? *Answer:* Checking 64 tag comparators in parallel increases hit latency and dynamic power on every single load/store.
- **Common Trap:** Thinking higher associativity reduces *capacity* misses—it only reduces *conflict* misses.
</details>

<details>
<summary>41. [Intermediate] Calculate AMAT for a 2-level cache: L1 hit = 1 cycle, L1 miss rate = 4%, L2 hit = 10 cycles, L2 local miss rate = 20%, RAM penalty = 200 cycles.</summary>

- **Concise Answer:** $\text{AMAT} = 1 + 0.04 \times (10 + 0.20 \times 200) = 1 + 0.04 \times 50 = \mathbf{3.0\text{ cycles}}$.
- **Go Deeper:** Notice the distinction between **local miss rate** (misses in L2 / accesses to L2 = 20%) and **global miss rate** (misses in L2 / all CPU memory accesses = $0.04 \times 0.20 = 0.8\%$). Always multiply L1 miss rate by L2's *local* miss rate in the nested formula.
- **Likely Follow-Up:** Which term dominates AMAT if L1 miss rate doubles to 8%? *Answer:* $\text{AMAT} = 1 + 0.08 \times 50 = 5.0\text{ cycles}$ (+67% slower memory access).
- **Common Trap:** Plugging *global* miss rate into the nested L2 term, or forgetting to include L2 hit time inside the L1 miss penalty.
</details>

<details>
<summary>42. [Basic] Compare Write-Through and Write-Back cache policies (and Write-Allocate vs. No-Write-Allocate).</summary>

- **Concise Answer:** **Write-Through** updates both the cache and lower memory on every write (simpler coherence, high memory bandwidth usage, usually paired with a **Write Buffer**); **Write-Back** updates only the cache and sets a **Dirty Bit**, deferring the memory write until eviction (much lower memory traffic, standard in modern CPUs).
- **Go Deeper:** On a write miss, **Write-Allocate** loads the line into cache before writing (standard with Write-Back); **No-Write-Allocate** writes directly to lower memory without caching (often paired with Write-Through).
- **Likely Follow-Up:** Why does Write-Back require a Dirty Bit? *Answer:* So the cache knows on eviction whether the line was modified (must be written to L2/RAM) or clean (can be silently discarded).
- **Common Trap:** Assuming Write-Through eliminates the need for cache coherence—other cores still hold cached copies that must be invalidated or updated.
</details>

<details>
<summary>43. [Intermediate] Explain the 3 Cs of cache misses and one hardware or software fix for each.</summary>

- **Concise Answer:** **Compulsory (cold)** misses occur on the first access to a block (fixed by larger line size or hardware prefetching); **Capacity** misses occur when the working set exceeds cache size (fixed by larger cache or cache blocking/tiling); **Conflict** misses occur when multiple active blocks map to the same set (fixed by higher associativity or victim caches).
- **Go Deeper:** A 4th "C"—**Coherency** misses—is added in multicore systems when another core invalidates a shared cache line.
- **Likely Follow-Up:** Which of the 3 Cs is zero in a fully associative cache? *Answer:* **Conflict** misses.
- **Common Trap:** Calling misses in a fully associative cache "conflict misses"—by definition, misses in a fully associative cache are either compulsory or capacity.
</details>

<details>
<summary>44. [Advanced] What is VIPT (Virtually Indexed, Physically Tagged) cache aliasing, and how do CPUs prevent it?</summary>

- **Concise Answer:** In a VIPT L1 cache, two different virtual addresses mapping to the same physical page (synonyms) can index into *different* cache sets if index bits extend into the virtual page number, causing duplicate stale copies. CPUs prevent this by keeping $(\text{Cache Size} / \text{Associativity}) \le \text{Page Size}$ so all index bits come solely from the invariant page offset.
- **Go Deeper:** With 4 KB pages (12 offset bits) and 64-byte lines (6 offset bits), 6 index bits ($2^6 = 64$ sets) fit inside the page offset. An 8-way cache can thus be $8 \times 64 \times 64\text{ B} = 32\text{ KB}$ without aliasing.
- **Likely Follow-Up:** Why use VIPT instead of PIPT for L1? *Answer:* VIPT overlaps L1 set indexing with the TLB lookup in parallel, saving 1+ cycles on every load.
- **Common Trap:** Thinking you can freely scale an L1 VIPT cache to 128 KB with 4-way associativity and 4 KB pages without OS page-coloring or hardware synonym checks.
</details>

<details>
<summary>45. [Intermediate] How do cache blocking (tiling) and cache-oblivious algorithms improve performance?</summary>

- **Concise Answer:** **Cache blocking (tiling)** partitions loops/matrices into small sub-blocks sized to fit in L1/L2 cache so data is reused before eviction; **cache-oblivious** algorithms use recursive divide-and-conquer (e.g., recursive matrix multiply) so subproblems automatically fit every cache level without hardcoding cache sizes.
- **Go Deeper:** In naive matrix multiplication ($C = A \times B$), scanning columns of $B$ strides across memory and thrashes L1/L2. Tiling into $B \times B$ blocks reduces cache misses from $O(N^3)$ to $O(N^3 / (L \sqrt{M}))$.
- **Likely Follow-Up:** What is the main practical trade-off of cache-oblivious vs. tuned blocked code? *Answer:* Cache-oblivious code is portable across machines, but hand-tuned blocked code with SIMD intrinsics and prefetching usually achieves higher peak utilization.
- **Common Trap:** Believing $O(N^3)$ arithmetic complexity changes—blocking reduces *memory traffic*, not FLOP count.
</details>

<details>
<summary>46. [Intermediate] Compare Inclusive, Exclusive, and Non-Inclusive cache hierarchies (e.g., L2/L3).</summary>

- **Concise Answer:** **Inclusive** caches require every line in L1/L2 to also exist in L3 (simplifies coherence snooping via L3 back-invalidation, but wastes capacity on duplicates); **Exclusive** caches ensure a line lives in *only one* level (maximizes effective capacity, moves lines on eviction/fill); **Non-Inclusive** allows either without strict enforcement.
- **Go Deeper:** Intel server CPUs historically favored inclusive L3s to act as a coherence filter for many cores, whereas AMD Ryzen often uses victim/exclusive L3 designs to maximize total usable cache capacity.
- **Likely Follow-Up:** What happens in a strictly inclusive L3 when an L3 line is evicted? *Answer:* The L3 must send a **back-invalidation** to evict that line from L1/L2 as well.
- **Common Trap:** Assuming an 8 MB inclusive L3 + 2 MB L2 gives 10 MB of unique cached data—in an inclusive hierarchy, total unique capacity is bounded by the L3 size (8 MB).
</details>

### Topic 9: Virtual Memory
<details>
<summary>47. [Intermediate] What is TLB Reach, and how do Huge Pages (2 MB / 1 GB) improve performance?</summary>

- **Concise Answer:** **TLB Reach** is the maximum memory mapped without a TLB miss ($\text{TLB Entries} \times \text{Page Size}$). Huge Pages (e.g., 2 MB instead of 4 KB) expand TLB reach by $512\times$ with the same number of TLB entries, slashing TLB misses and page-walk overhead for large workloads like databases and JVMs.
- **Go Deeper:** With 64 L1 dTLB entries, 4 KB pages cover only $256\text{ KB}$, whereas 2 MB pages cover $128\text{ MB}$. Huge pages also shrink page table memory and reduce 4-level walks to 3 levels.
- **Likely Follow-Up:** What are the downsides of huge pages? *Answer:* Internal fragmentation (wasted RAM for small allocations), slower page zeroing/copy-on-write, and memory compaction stalls (e.g., Linux Transparent Huge Pages).
- **Common Trap:** Thinking huge pages eliminate page faults—they reduce *TLB misses* and page table depth, though unbacked pages still fault on first touch.
</details>

<details>
<summary>48. [Basic] Why do 64-bit CPUs use multi-level (hierarchical) page tables instead of a single flat page table?</summary>

- **Concise Answer:** A flat page table for a 48-bit virtual address space with 4 KB pages ($2^{36}$ entries $\times 8$ bytes) would require **512 GB per process**, whereas a 4-level radix tree (e.g., x86-64 PML4) allocates lower-level tables *only* for actually used virtual regions.
- **Go Deeper:** A 48-bit x86-64 address splits into 9+9+9+9 bits for the 4 page-table levels plus 12 bits for the 4 KB page offset, fitting each 512-entry table neatly into one 4 KB page.
- **Likely Follow-Up:** What is the performance cost of a 4-level page table on a TLB miss? *Answer:* Up to 4 dependent memory reads (or 24+ accesses under nested virtualization) during the hardware page walk.
- **Common Trap:** Saying multi-level page tables make translation *faster*—they save *memory*; the **TLB** is what makes translation fast.
</details>

<details>
<summary>49. [Intermediate] Compare the cost and mechanism of a TLB Miss vs. a Page Fault.</summary>

- **Concise Answer:** A **TLB miss** is a hardware event (10–100 cycles) where the MMU's hardware page walker traverses page tables in RAM; a **Page Fault** is an OS kernel exception (microseconds for minor/CoW faults, milliseconds for disk-backed major faults) triggered when a page is unmapped, swapped out, or lacks permissions.
- **Go Deeper:** Minor page faults (e.g., demand-zeroed heap page or Copy-on-Write) allocate/map a RAM frame without disk I/O (~1–5 $\mu\text{s}$); major page faults require reading from SSD/HDD (~100 $\mu\text{s}$–10 ms) and deschedule the thread.
- **Likely Follow-Up:** Can a TLB miss happen without a page fault? *Answer:* Yes, overwhelmingly most TLB misses find a valid PTE in RAM and never trap to the OS.
- **Common Trap:** Using "TLB miss" and "page fault" interchangeably.
</details>

<details>
<summary>50. [Advanced] Compare Virtually Indexed Virtually Tagged (VIVT), VIPT, and PIPT caches.</summary>

- **Concise Answer:** **VIVT** is fastest (no TLB needed on hit) but suffers from homonyms (same VA in different processes) and synonyms (aliasing), requiring TLB/cache flushes on context switch; **PIPT** is simplest for coherence and aliasing but waits for TLB translation; **VIPT** overlaps L1 indexing with TLB lookup to get near-VIVT speed with PIPT safety.
- **Go Deeper:** Modern CPUs almost universally use **VIPT for L1** (sized so index bits stay within the page offset) and **PIPT for L2/L3** (where access latency is already 10–40 cycles and physical tags simplify multicore coherence).
- **Likely Follow-Up:** How could VIVT avoid flushing on context switch? *Answer:* By tagging every cache line with an ASID/PCID, though synonyms within the same process still remain problematic.
- **Common Trap:** Assuming L2 and L3 caches are also VIPT—they are typically PIPT.
</details>

<details>
<summary>51. [Intermediate] Why must Memory-Mapped I/O (MMIO) regions be marked uncacheable in page tables?</summary>

- **Concise Answer:** MMIO addresses map to live hardware device registers whose values can change asynchronously (e.g., status bits) and whose reads/writes trigger physical side effects; caching them would return stale data or suppress/reorder device commands.
- **Go Deeper:** On x86, MMIO pages use **UC (Uncacheable)** or **WC (Write-Combining)** attributes via PAT/MTRR, and drivers use memory barriers (`mmio_wmb()`) to enforce strict ordering.
- **Likely Follow-Up:** When is Write-Combining (WC) used instead of strict Uncacheable (UC)? *Answer:* For GPU framebuffers or NIC ring descriptors where coalescing sequential writes into burst transfers boosts bandwidth without needing read side-effect ordering.
- **Common Trap:** Thinking `volatile` in C alone is enough—`volatile` stops *compiler* reordering, not *CPU caching* or *hardware store-buffer* reordering.
</details>

### Topic 10: I/O & DMA
<details>
<summary>52. [Basic] Compare Polling (Programmed I/O), Interrupt-Driven I/O, and DMA.</summary>

- **Concise Answer:** **Polling** busy-waits in a CPU loop checking a status register (lowest latency, wastes 100% CPU while waiting); **Interrupts** let the CPU do other work until the device signals completion (good for low-rate events, high context-switch overhead at high IOPS); **DMA** offloads bulk RAM-to-device transfers to a dedicated controller, interrupting the CPU only once per block/batch.
- **Go Deeper:** Ultra-fast NVMe SSDs and 100 GbE NICs often return to **hybrid polling** (e.g., Linux `io_uring` `SQPOLL`, DPDK) because interrupt overhead (~1–2 $\mu\text{s}$) exceeds hardware latency at millions of IOPS.
- **Likely Follow-Up:** What 4 parameters does the CPU write to initialize a DMA transfer? *Answer:* Source/destination RAM address, device port/address, transfer byte count, and direction/control flags.
- **Common Trap:** Claiming polling is *always* worse than interrupts—at extreme packet/I/O rates, polling beats interrupts on both latency and throughput.
</details>

<details>
<summary>53. [Intermediate] What is DMA Cycle Stealing, and how does it affect CPU execution?</summary>

- **Concise Answer:** **Cycle stealing** occurs when the DMA controller arbitrates for the memory bus and transfers one word/burst per bus cycle while the CPU is paused from accessing RAM, allowing DMA and CPU to interleave without halting the CPU for the entire transfer.
- **Go Deeper:** If the CPU hits in its L1/L2/L3 caches, it continues executing at full speed during DMA cycle stealing; it only stalls if it suffers a cache miss and contends for the memory controller.
- **Likely Follow-Up:** How does cache coherence interact with DMA on modern x86 vs. ARM systems? *Answer:* x86 enforces hardware I/O-to-cache coherence (often injecting DMA writes directly into L3 via DDIO), whereas non-coherent ARM SoCs require explicit software cache flush/invalidate around DMA.
- **Common Trap:** Thinking DMA halts the CPU for the entire multi-megabyte transfer (that is *burst mode* on a single shared bus, not cycle stealing).
</details>

<details>
<summary>54. [Intermediate] Why does NVMe outperform SATA/AHCI by an order of magnitude?</summary>

- **Concise Answer:** **AHCI** was built for spinning disks over SATA with **1 command queue of 32 entries** and high register-access overhead, whereas **NVMe** runs directly over PCIe lanes with up to **64K queues of 64K commands each**, allowing every CPU core to submit I/O lock-free in parallel.
- **Go Deeper:** AHCI requires uncacheable MMIO reads/writes per command and a single lock-contended completion path; NVMe uses lockless Submission/Completion rings in host RAM with per-core MSI-X interrupts.
- **Likely Follow-Up:** What is the maximum theoretical bandwidth of PCIe 4.0 x4 (typical M.2 NVMe)? *Answer:* ~7.88 GB/s unidirectional (~8 GB/s minus 128b/130b encoding overhead), vs. ~600 MB/s for SATA III.
- **Common Trap:** Attributing NVMe's speed solely to faster NAND flash—the protocol/queueing bottleneck in AHCI was just as limiting.
</details>

<details>
<summary>55. [Basic] Compare Memory-Mapped I/O (MMIO) and Port-Mapped I/O (PMIO / Isolated I/O).</summary>

- **Concise Answer:** **MMIO** assigns device registers to the normal physical memory address space so standard `LOAD`/`STORE` instructions and virtual memory protection apply; **PMIO** (e.g., x86 `IN`/`OUT`) uses a separate I/O address space accessed only via dedicated privileged instructions.
- **Go Deeper:** ARM and RISC-V use exclusively MMIO. Even x86 uses MMIO for almost all modern devices (PCIe BARs, APIC, GPUs), retaining `IN`/`OUT` mainly for legacy PC hardware compatibility.
- **Likely Follow-Up:** How does MMIO simplify user-space drivers (e.g., DPDK, GPU compute)? *Answer:* The OS can `mmap()` a device's physical BAR into a process's virtual address space with page-level permissions, avoiding syscall overhead on every register write.
- **Common Trap:** Thinking MMIO reduces the physical RAM you can install—on 64-bit systems with 48+ bit physical addressing, reserving a few GB of physical address space for PCIe BARs has negligible impact.
</details>

<details>
<summary>56. [Intermediate] Compare Centralized vs. Distributed bus arbitration and Daisy-Chaining vs. Polling/Independent Request.</summary>

- **Concise Answer:** **Centralized arbitration** uses a single hardware arbiter granting bus access via **Daisy-Chaining** (simple, fixed physical priority, starves far devices), **Polling** (arbiter cycles IDs), or **Independent Request** (fastest, separate Req/Gnt lines per master); **Distributed arbitration** lets devices negotiate directly via wired-OR priority lines without a central arbiter.
- **Go Deeper:** Modern high-speed interconnects (PCIe, CPU-to-CPU UPI/Infinity Fabric) replaced shared parallel buses with **point-to-point packet-switched links**, eliminating shared-bus electrical loading and arbitration bottlenecks.
- **Likely Follow-Up:** Why did PCIe replace parallel PCI? *Answer:* Parallel buses suffer from clock skew across traces and shared electrical capacitance at high frequencies; differential serial PCIe lanes scale to tens of GHz.
- **Common Trap:** Confusing bus *arbitration* (deciding who owns the bus next) with *handshaking* (synchronizing data transfer between master and slave).
</details>

### Topic 11: Performance & Amdahl's Law
<details>
<summary>57. [Basic] State the Iron Law of Processor Performance and explain how each factor trades off.</summary>

- **Concise Answer:** $\text{CPU Time} = \text{Instruction Count (IC)} \times \text{CPI} \times T_{\text{clk}}$ ($\frac{\text{IC} \times \text{CPI}}{f_{\text{clk}}}$). Compiler/ISA choices primarily affect `IC`, microarchitecture/caches affect `CPI`, and circuit/pipeline depth affect $T_{\text{clk}}$.
- **Go Deeper:** Optimizing one factor often worsens another: CISC lowers `IC` but can raise `CPI` or $T_{\text{clk}}$; deeper pipelines lower $T_{\text{clk}}$ (higher GHz) but raise `CPI` via larger branch misprediction and load-use penalties.
- **Likely Follow-Up:** If CPU A has a 4 GHz clock and CPI 2.0, and CPU B has a 3 GHz clock and CPI 1.2 for the same binary, which is faster? *Answer:* CPU B ($\text{Time} \propto 1.2 / 3 = 0.40$ vs. $2.0 / 4 = 0.50$, so CPU B is $1.25\times$ faster).
- **Common Trap:** Comparing CPUs by clock frequency (GHz) alone—the classic "megahertz myth."
</details>

<details>
<summary>58. [Basic] Worked Numerical: 80% of a program is parallelizable and runs on 8 cores (20% is strictly serial). What is the speedup and the $\infty$-core ceiling?</summary>

- **Concise Answer:** By Amdahl's Law, $S = \frac{1}{(1 - 0.80) + \frac{0.80}{8}} = \frac{1}{0.20 + 0.10} = \mathbf{3.33\times}$. Even with infinite cores, speedup is capped at $\frac{1}{1 - 0.80} = \mathbf{5\times}$.
- **Go Deeper:** Amdahl's Law assumes a **fixed problem size**; the 20% serial fraction quickly dominates as core count grows, explaining why single-thread performance (and reducing lock contention) remains vital on many-core servers.
- **Likely Follow-Up:** To achieve $8\times$ speedup on 16 cores, how small must the serial fraction $s = 1 - f$ be? *Answer:* $\frac{1}{s + (1-s)/16} = 8 \implies s + \frac{1-s}{16} = 0.125 \implies 15s + 1 = 2 \implies s = \frac{1}{15} \approx 6.7\%$.
- **Common Trap:** Multiplying speedup linearly by core count ($8\times$ on 8 cores) while ignoring the serial bottleneck.
</details>

<details>
<summary>59. [Intermediate] How does Gustafson's Law differ from Amdahl's Law, and when does each apply?</summary>

- **Concise Answer:** **Amdahl's Law** fixes the *problem size* (strong scaling) and shows diminishing returns as cores increase; **Gustafson's Law** fixes the *execution time* (weak scaling), assuming users scale the workload up to fill available cores: $S(N) = N - s(N - 1)$ where $s$ is the serial fraction of the parallel run.
- **Go Deeper:** In weather simulation or 3D rendering, scientists don't run the same 1990 grid faster—they increase resolution to fit an overnight window. Because the parallel work grows with $N$ while serial setup stays roughly constant, speedup scales nearly linearly.
- **Likely Follow-Up:** Does Gustafson's Law violate Amdahl's Law? *Answer:* No—they model two different scaling regimes (fixed work vs. fixed time).
- **Common Trap:** Claiming Gustafson's Law applies when you have a fixed-size latency-sensitive API request (that's Amdahl's regime).
</details>

<details>
<summary>60. [Intermediate] Explain the Roofline Model and how to tell if a kernel is compute-bound or memory-bound.</summary>

- **Concise Answer:** The **Roofline Model** plots achievable performance ($\text{GFLOP/s}$) against **Arithmetic Intensity** ($\text{FLOPs / Byte}$ of DRAM traffic), bounded by two ceilings: $\min(\text{Peak Compute},\; \text{Peak Memory Bandwidth} \times \text{AI})$. Kernels left of the **ridge point** are memory-bound; kernels right of it are compute-bound.
- **Go Deeper:** Ridge point $\text{AI}_{\text{ridge}} = \frac{\text{Peak GFLOP/s}}{\text{Peak GB/s}}$. For example, on a GPU with $10\text{ TFLOP/s}$ and $500\text{ GB/s}$, $\text{AI}_{\text{ridge}} = 20\text{ FLOP/byte}$. Vector addition ($\text{AI} \approx 0.08$) is deeply memory-bound; dense GEMM with tiling ($\text{AI} \gg 20$) is compute-bound.
- **Likely Follow-Up:** How do you optimize a memory-bound kernel in the Roofline view? *Answer:* Increase Arithmetic Intensity via cache blocking/operator fusion (fewer DRAM bytes), or compress data (e.g., FP16/INT8).
- **Common Trap:** Trying to speed up a memory-bound kernel by adding SIMD/FMA optimizations—if you're hitting the bandwidth roof, more FLOPs/cycle won't help.
</details>

<details>
<summary>61. [Intermediate] Why does SPEC CPU use the Geometric Mean of normalized speedup ratios instead of the Arithmetic Mean?</summary>

- **Concise Answer:** Normalized execution-time ratios are sensitive to which machine is chosen as the reference when averaged arithmetically, whereas the **Geometric Mean** ($\left(\prod_{i=1}^n r_i\right)^{1/n}$) is **reference-independent**: switching the baseline machine scales all ratios uniformly and preserves the exact relative ranking between any two CPUs.
- **Go Deeper:** Arithmetic mean of raw *execution times* is valid for a specific workload mix (proportional to total runtime), whereas geometric mean is specifically for *dimensionless speedup ratios*. Harmonic mean is used for averaging *rates* (e.g., IPS, bandwidth) over equal work.
- **Likely Follow-Up:** What is the difference between `SPECrate` and `SPECspeed`? *Answer:* `SPECspeed` measures single-task latency (time to finish 1 copy); `SPECrate` measures multi-core throughput (running $N$ copies simultaneously).
- **Common Trap:** Using arithmetic mean on speedup ratios (e.g., averaging $2\times$ and $0.5\times$ to get $1.25\times$ instead of $1.0\times$).
</details>

### Topic 12: Parallelism & Multicore
<details>
<summary>62. [Basic] Describe Flynn's Taxonomy (SISD, SIMD, MISD, MIMD) with one real-world example of each.</summary>

- **Concise Answer:** **SISD** (1 instruction stream, 1 data stream: classic single-core CPU), **SIMD** (1 instruction, many data: x86 AVX-512 / ARM NEON), **MISD** (many instructions, 1 data: rare, e.g., fault-tolerant triple-modular-redundant flight controllers), and **MIMD** (many instructions, many data: modern multicore CPUs and distributed clusters).
- **Go Deeper:** GPUs are best described as **SIMT** (Single Instruction, Multiple Threads)—a hybrid of SIMD and MIMD where hardware manages per-thread program counters and divergence masks across warps/wavefronts.
- **Likely Follow-Up:** Why is MIMD dominant for general-purpose computing? *Answer:* Independent cores can run unrelated OS processes or irregular, branch-heavy threads simultaneously.
- **Common Trap:** Classifying modern multicore CPUs as purely SISD—each core may execute a single thread, but the chip as a whole is MIMD (with SIMD units inside each core).
</details>

<details>
<summary>63. [Intermediate] Walk through the MESI cache coherence states and what happens when Core 1 writes to a line Shared by Core 0 and Core 1.</summary>

- **Concise Answer:** **M** (Modified: dirty, only here), **E** (Exclusive: clean, only here), **S** (Shared: clean, possibly in other caches), **I** (Invalid). When Core 1 writes to an **S** line, it broadcasts an **Invalidate (Read-For-Ownership / RFO)**; Core 0 transitions its copy **S $\to$ I**, and Core 1 transitions **S $\to$ M**.
- **Go Deeper:** Adding the **O (Owned)** state in **MOESI** (used by AMD) allows a core with a dirty line to share it directly with another core's cache (**M $\to$ O**, reader gets **S**) without writing back to RAM first, saving memory bandwidth.
- **Likely Follow-Up:** Why does the **E (Exclusive)** state exist in MESI instead of just MSI? *Answer:* If a core reads a private variable, it enters **E**; a subsequent write transitions **E $\to$ M** silently with *zero* bus invalidation traffic.
- **Common Trap:** Thinking cache coherence ensures atomic `x++` across cores—coherence only orders single-line reads/writes; read-modify-write still requires `LOCK`/atomic instructions.
</details>

<details>
<summary>64. [Intermediate] What is False Sharing, how do you detect it, and how do you fix it?</summary>

- **Concise Answer:** **False Sharing** occurs when two cores repeatedly write to *independent* variables that happen to reside on the *same* 64-byte cache line, causing the MESI protocol to ping-pong the line between **M** and **I** across cores and destroying throughput.
- **Go Deeper:** Detect it using hardware performance counters (`perf c2c` on Linux for HITM—Hit Modified—events). Fix it by padding/aligning per-thread structs to cache-line boundaries (`alignas(64)` in C++ / `@Contended` in Java) or accumulating in thread-local variables before a single merge.
- **Likely Follow-Up:** Does false sharing happen when two cores only *read* different variables on the same cache line? *Answer:* No—both cores hold the line in **S (Shared)** with zero invalidations.
- **Common Trap:** Confusing false sharing with a data race—false sharing is *correct* (different variables, no race) and only hurts *performance*.
</details>

<details>
<summary>65. [Advanced] Why do we need Memory Barriers (Fences) / Acquire-Release semantics even when hardware caches are coherent?</summary>

- **Concise Answer:** Cache coherence guarantees all cores eventually see writes to a *single* address in order, but **Store Buffers**, **Invalidation Queues**, and out-of-order execution can reorder loads/stores across *different* addresses; memory barriers enforce cross-address ordering (**Memory Consistency**).
- **Go Deeper:** In producer-consumer (`data = 42; flag = 1;`), a relaxed CPU (ARM/RISC-V) can make `flag = 1` visible before `data = 42`. Using `store(release)` on `flag` and `load(acquire)` on the consumer prevents stores before the release from moving after it, and loads after the acquire from moving before it.
- **Likely Follow-Up:** Why does x86 (TSO) rarely need explicit fences for producer-consumer, while ARM (weak ordering) does? *Answer:* x86's Total Store Order forbids Store-Store and Load-Load reordering in hardware (only Store-Load can reorder), whereas ARM allows all four unless fenced.
- **Common Trap:** Assuming `std::atomic` with `memory_order_relaxed` prevents reordering—it only guarantees atomicity, not ordering.
</details>

<details>
<summary>66. [Intermediate] Compare SIMD (CPU AVX/NEON) and SIMT (GPU Warps/Wavefronts), especially on branching.</summary>

- **Concise Answer:** **SIMD** exposes explicit vector registers/lanes (e.g., 8 floats in AVX-256) controlled by one thread, requiring manual masking (`vblend`) for branches; **SIMT** runs groups of scalar-looking threads (e.g., 32-thread CUDA warps) sharing one PC, where hardware automatically masks inactive threads on **warp divergence**.
- **Go Deeper:** On an `if/else` branch where half a warp takes `if` and half takes `else`, SIMT executes both paths serially with execution masks, halving effective throughput.
- **Likely Follow-Up:** Why do GPUs dedicate far more die area to ALUs and registers than to large caches and branch predictors? *Answer:* GPUs hide memory latency by **zero-overhead context switching** across thousands of resident threads/warps rather than by caching or speculating for one thread.
- **Common Trap:** Thinking GPU threads in a warp execute completely independently like CPU threads—diverging within a warp still serializes execution.
</details>

---

**Navigation:** [Previous: 11-parallelism-and-multicore.md](../11-parallelism-and-multicore.md) | [Section Index](../README.md) | [Next: 13-cheatsheets](../13-cheatsheets/00-coa-cheatsheets.md)
