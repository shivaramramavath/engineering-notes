# Formulas & Numericals Quick Reference

> **Summary:** Master formula sheet for CS fundamentals interviews with exact variables, units, and verified worked micro-examples.

---

## Table of Contents

1. [COA & OS Performance Formulas](#1-coa--os-performance-formulas)
2. [Computer Networks & Queueing Formulas](#2-computer-networks--queueing-formulas)
3. [Software Engineering Metrics](#3-software-engineering-metrics)
4. [Machine Learning Metrics & Formulas](#4-machine-learning-metrics--formulas)

---

## 1. COA & OS Performance Formulas

### 1.1 Amdahl's Law

$$S_{overall} = \frac{1}{(1 - p) + \frac{p}{s}}$$

- $p$: fraction of execution time that can be enhanced ($0 \le p \le 1$).
- $s$: speedup factor of the enhanced portion ($s > 1$).
- Maximum speedup as $s \to \infty$: $S_{max} = \frac{1}{1 - p}$.

**Worked Micro-Example:** If $p = 0.80$ of a program is parallelised with $s = 4$:
$$S_{overall} = \frac{1}{(1 - 0.80) + \frac{0.80}{4}} = \frac{1}{0.20 + 0.20} = 2.5\times$$

---

### 1.2 CPU Time

$$CPU\ Time = IC \times CPI \times T_{clk} = \frac{IC \times CPI}{f}$$

- $IC$: Instruction Count.
- $CPI$: Average Cycles Per Instruction ($\sum (CPI_i \times \text{Fraction}_i)$).
- $T_{clk}$: Clock cycle time ($1 / f$); $f$: Clock frequency (Hz).

**Worked Micro-Example:** $IC = 10^9$ instructions, $CPI = 1.5$, $f = 3\text{ GHz} = 3 \times 10^9\text{ Hz}$:
$$CPU\ Time = \frac{10^9 \times 1.5}{3 \times 10^9} = 0.5\text{ s}$$

---

### 1.3 Average Memory Access Time (AMAT)

- **Single-level cache:**
  $$AMAT = T_{hit} + (\text{Miss Rate} \times \text{Miss Penalty})$$
- **Two-level cache (L1 + L2):**
  $$AMAT = T_{L1} + MR_{L1} \times \left(T_{L2} + MR_{L2,\text{local}} \times \text{Miss Penalty}_{L2}\right)$$

**Worked Micro-Example:** $T_{L1} = 1\text{ ns}$, $MR_{L1} = 0.05$, $T_{L2} = 10\text{ ns}$, $MR_{L2,\text{local}} = 0.20$, $\text{Miss Penalty}_{L2} = 100\text{ ns}$:
$$AMAT = 1 + 0.05 \times (10 + 0.20 \times 100) = 1 + 0.05 \times 30 = 2.5\text{ ns}$$

---

### 1.4 Effective Access Time (EAT) with TLB

Assuming a single-level page table in physical memory (no page fault):

$$EAT = h \cdot (T_{TLB} + T_{mem}) + (1 - h) \cdot (T_{TLB} + 2T_{mem})$$

- $h$: TLB hit ratio ($0 \le h \le 1$).
- $T_{TLB}$: TLB lookup time; $T_{mem}$: main memory access time.
- Note: For a $k$-level page table, a TLB miss requires $k$ memory accesses for the page-table walk plus $1$ for the data = $(k + 1)T_{mem}$.

**Worked Micro-Example:** $h = 0.90$, $T_{TLB} = 10\text{ ns}$, $T_{mem} = 100\text{ ns}$ (1-level page table):
$$EAT = 0.90 \times (10 + 100) + 0.10 \times (10 + 200) = 99 + 21 = 120\text{ ns}$$

---

## 2. Computer Networks & Queueing Formulas

### 2.1 Little's Law

$$L = \lambda \times W$$

- $L$: Average number of items in a stable system.
- $\lambda$: Average arrival rate (items per unit time).
- $W$: Average time an item spends in the system.

**Worked Micro-Example:** An API receives $\lambda = 200\text{ req/s}$ with average latency $W = 0.05\text{ s}$:
$$L = 200 \times 0.05 = 10\text{ concurrent requests}$$

---

### 2.2 Bandwidth-Delay Product (BDP)

$$BDP = \text{Bandwidth} \times RTT$$

- Units: Convert Bandwidth to **bits/s** (or Bytes/s) and $RTT$ to **seconds** so $BDP$ is in **bits** (or Bytes).
- Represents the amount of in-flight data needed to keep the pipe 100% full (minimum TCP window size).

**Worked Micro-Example:** $\text{Bandwidth} = 100\text{ Mbps} = 10^8\text{ bps}$, $RTT = 40\text{ ms} = 0.04\text{ s}$:
$$BDP = 10^8 \times 0.04 = 4 \times 10^6\text{ bits} = 500{,}000\text{ bytes} \approx 488.3\text{ KiB}$$

---

### 2.3 Mathis TCP Throughput Equation

$$\text{Throughput} \le \frac{MSS}{RTT} \times \frac{C}{\sqrt{p}}$$

- $MSS$: Maximum Segment Size (bits or bytes).
- $RTT$: Round-Trip Time (seconds).
- $p$: Packet loss probability ($0 < p \le 1$).
- $C$: Constant ($\approx 1.22$ or $\sqrt{3/2}$ for standard delayed-ACK assumptions).

**Worked Micro-Example:** $MSS = 1460\text{ B} = 11{,}680\text{ bits}$, $RTT = 0.05\text{ s}$, $p = 0.0001$ ($10^{-4}$), $C = 1.22$:
$$\text{Throughput} \le \frac{11{,}680}{0.05} \times \frac{1.22}{\sqrt{10^{-4}}} = 233{,}600 \times 122 \approx 28.5\text{ Mbps}$$

---

### 2.4 Nyquist & Shannon Channel Capacity

- **Nyquist (noiseless channel):**
  $$C = 2 B \log_2 M\quad (\text{bps})$$
- **Shannon-Hartley (noisy channel):**
  $$C = B \log_2(1 + SNR)\quad (\text{bps})$$
  where $SNR = 10^{SNR_{dB}/10}$ (linear ratio, **not** dB).

**Worked Micro-Example:** Bandwidth $B = 3\text{ kHz} = 3000\text{ Hz}$, $SNR_{dB} = 30\text{ dB} \implies SNR = 10^{30/10} = 1000$:
$$C = 3000 \times \log_2(1001) \approx 3000 \times 9.967 \approx 29{,}902\text{ bps}$$

---

## 3. Software Engineering Metrics

### 3.1 PERT Estimation

$$E = \frac{O + 4M + P}{6}, \qquad \sigma = \frac{P - O}{6}, \qquad \text{Variance} = \sigma^2$$

- $O$: Optimistic, $M$: Most Likely, $P$: Pessimistic estimate.

**Worked Micro-Example:** $O = 4\text{ d}$, $M = 7\text{ d}$, $P = 16\text{ d}$:
$$E = \frac{4 + 4(7) + 16}{6} = \frac{48}{6} = 8\text{ days}, \qquad \sigma = \frac{16 - 4}{6} = 2\text{ days}$$

---

### 3.2 Basic COCOMO

$$\text{Effort} = a \times (KLOC)^b\quad (\text{Person-Months}), \qquad TDEV = c \times (\text{Effort})^d\quad (\text{Months})$$

| Mode | $a$ | $b$ | $c$ | $d$ |
| :--- | :--- | :--- | :--- | :--- |
| Organic (small, familiar) | $2.4$ | $1.05$ | $2.5$ | $0.38$ |
| Semi-Detached (medium) | $3.0$ | $1.12$ | $2.5$ | $0.35$ |
| Embedded (tight constraints) | $3.6$ | $1.20$ | $2.5$ | $0.32$ |

**Worked Micro-Example:** Organic project with $10\text{ KLOC}$:
$$\text{Effort} = 2.4 \times 10^{1.05} \approx 2.4 \times 11.22 \approx 26.93\text{ PM}$$

---

### 3.3 Cyclomatic Complexity

$$V(G) = E - N + 2P = D + 1$$

- $E$: Control-flow graph edges, $N$: nodes, $P$: connected components ($P = 1$ for a single function).
- $D$: Number of binary decision points (`if`, `while`, `for`, `case`, `&&`, `||`).

**Worked Micro-Example:** Function with $E = 14$ edges, $N = 11$ nodes, $P = 1$:
$$V(G) = 14 - 11 + 2(1) = 5\text{ linearly independent paths}$$

---

## 4. Machine Learning Metrics & Formulas

### 4.1 Classification Metrics (from Confusion Matrix)

$$\text{Precision} = \frac{TP}{TP + FP}, \qquad \text{Recall} = \frac{TP}{TP + FN}, \qquad F_1 = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$

**Worked Micro-Example:** $TP = 40$, $FP = 10$, $FN = 20$:
$$\text{Precision} = \frac{40}{50} = 0.80, \qquad \text{Recall} = \frac{40}{60} \approx 0.667, \qquad F_1 = \frac{2 \times 0.80 \times 0.667}{0.80 + 0.667} \approx 0.727$$

---

### 4.2 Decision Tree Impurity: Entropy & Gini

- **Shannon Entropy:**
  $$H(S) = -\sum_{i=1}^{c} p_i \log_2 p_i$$
- **Gini Impurity:**
  $$G(S) = 1 - \sum_{i=1}^{c} p_i^2$$
- **Information Gain:**
  $$IG(S, A) = H(S) - \sum_{v \in \text{Values}(A)} \frac{|S_v|}{|S|} H(S_v)$$

**Worked Micro-Example:** Binary node with $p_1 = 0.5, p_2 = 0.5$:
$$H(S) = -(0.5 \log_2 0.5 + 0.5 \log_2 0.5) = 1.0\text{ bit}, \qquad G(S) = 1 - (0.25 + 0.25) = 0.50$$

---

### 4.3 Ordinary Least Squares (OLS)

- **Closed-form (Matrix Normal Equation):**
  $$\hat{\beta} = (X^T X)^{-1} X^T y$$
- **Simple Linear Regression ($y = \beta_0 + \beta_1 x$):**
  $$\beta_1 = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n}(x_i - \bar{x})^2}, \qquad \beta_0 = \bar{y} - \beta_1 \bar{x}$$

---

**Navigation:** [Previous: One-Page Revision Per Subject](./one-page-revision-per-subject.md) | [Module Index](./README.md) | [Next: Comparison Tables Master List](./comparison-tables-master-list.md)
