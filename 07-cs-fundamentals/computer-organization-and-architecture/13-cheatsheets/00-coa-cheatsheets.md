# COA Quick-Reference Cheatsheets

> **Summary:** One-stop formula, bit-layout, and architecture comparison cheatsheet for rapid COA exam and interview revision.

---

## 1. Data Representation & IEEE 754
- **Two's Complement ($n$-bit):**
  - Range: $[-2^{n-1},\; 2^{n-1} - 1]$ | Negate: `~x + 1`
  - Signed Overflow: $C_{\text{in, MSB}} \oplus C_{\text{out, MSB}} = 1$ (two same-sign inputs $\to$ opposite-sign output).
- **IEEE 754 Layout:**
  - `binary32` (`float`): `1` Sign + `8` Exponent (bias `127`) + `23` Mantissa. Value $= (-1)^S \times (1.M)_2 \times 2^{E - 127}$.
  - `binary64` (`double`): `1` Sign + `11` Exponent (bias `1023`) + `52` Mantissa.
  - Special values: $E=0, M=0 \to \pm 0$; $E=0, M\neq 0 \to$ Subnormal; $E=\text{all } 1\text{s}, M=0 \to \pm\infty$; $E=\text{all } 1\text{s}, M\neq 0 \to \text{NaN}$.

## 2. Digital Logic & Timing
- **De Morgan's:** $\overline{A \cdot B} = \overline{A} + \overline{B}$ and $\overline{A + B} = \overline{A} \cdot \overline{B}$.
- **Universal Gates:** `NAND`, `NOR`. Number of $n$-variable Boolean functions: $2^{2^n}$.
- **Sequential Timing:**
  - Setup constraint (fixes $f_{\max}$): $T_{\text{clk}} \ge t_{c\text{-}q} + t_{\text{comb, max}} + t_{\text{setup}}$
  - Hold constraint (independent of $T_{\text{clk}}$): $t_{c\text{-}q} + t_{\text{comb, min}} \ge t_{\text{hold}}$

## 3. CPU, ISA, RISC vs. CISC
- **Instruction Cycle:** `Fetch -> Decode -> Execute -> Memory/Writeback -> Interrupt Check`.
- **Key Registers:** `PC` (next inst addr), `IR` (current inst), `MAR` (mem addr), `MDR` (mem data).
- **Addressing Modes:** Immediate (`Imm`), Register (`Reg[R]`), Direct (`Mem[Addr]`), Indirect (`Mem[Reg[R]]`), Base+Disp (`Mem[R + disp]`), Scaled Index (`Mem[B + I*S + D]`), PC-Relative (`PC + disp`).
- **RISC vs. CISC:** RISC = fixed 32-bit, load-store, 32+ regs, hardwired CU; CISC = variable-length, memory-ALU ops, decoded internally into RISC-like $\mu\text{ops}$.

## 4. Pipelining & Hazards
- **5-Stage Pipeline:** `IF -> ID -> EX -> MEM -> WB`.
- **Hazards:**
  - *Structural:* Resource conflict $\to$ split L1-I / L1-D caches.
  - *Data (RAW):* True dependency $\to$ Forwarding (`EX/MEM`, `MEM/WB` $\to$ `EX`), plus 1-cycle stall on Load-Use.
  - *Data (WAR/WAW):* Name dependencies (OoO) $\to$ Register Renaming.
  - *Control:* Branches $\to$ 2-bit BHT + BTB + Speculative Execution.
- **Effective CPI:** $\text{CPI}_{\text{eff}} = \text{CPI}_{\text{base}} + \sum (\text{freq}_i \times \text{stall}_i)$.

## 5. Cache Mapping & AMAT
- **Address Split (`Tag | Index | Offset`):**
  - $\text{Offset} = \log_2(\text{Block Size in bytes})$
  - $\text{Index} = \log_2(\text{Number of Sets})$, where $\text{Sets} = \frac{\text{Cache Size}}{\text{Block Size} \times \text{Associativity}}$
  - $\text{Tag} = \text{Address Bits} - \text{Index} - \text{Offset}$
- **3 Cs:** Compulsory (cold), Capacity (working set $>$ cache), Conflict (set collision; 0 in fully associative).
- **AMAT:** $\text{AMAT} = \text{Hit}_1 + \text{MR}_1 \times (\text{Hit}_2 + \text{MR}_{2,\text{local}} \times \text{MP}_{\text{Mem}})$.
- **Write Policies:** Write-Back + Write-Allocate (uses Dirty bit); Write-Through + No-Write-Allocate.

## 6. Virtual Memory (Hardware) & I/O
- **VA $\to$ PA:** `VPN | Offset` $\xrightarrow{\text{TLB / Page Walk}}$ `PFN | Offset` (12-bit offset for 4 KB page unchanged).
- **TLB Miss $\neq$ Page Fault:** TLB miss = hardware page walk; Page Fault = OS trap.
- **I/O:** Programmed (polling), Interrupt-Driven (IRQ/word), DMA (bus master + 1 completion IRQ; protected by **IOMMU**).

## 7. Performance Laws & Multicore
- **Iron Law:** $\text{Time} = \text{IC} \times \text{CPI} \times T_{\text{clk}} = \frac{\text{IC} \times \text{CPI}}{f}$.
- **MIPS:** $\frac{f}{\text{CPI} \times 10^6}$ (do not compare across ISAs).
- **Amdahl's Law:** $S_{\text{overall}} = \frac{1}{(1 - f) + \frac{f}{s}}$, $\;S_{\max} = \frac{1}{1 - f}$.
- **MESI States:** **M**odified (dirty, sole), **E**xclusive (clean, sole), **S**hared (clean, multi), **I**nvalid (stale).
- **False Sharing:** Two cores write *different* variables on the *same* 64-byte cache line $\to$ fix with `alignas(64)`.

---
**Navigation:** [Module Index](../README.md) | [Interview Bank](../12-interview-bank/README.md)
