# Module 03: Transport Layer (`03-transport-layer/`)

> **Scope:** Process-to-process multiplexing (ports and sockets), UDP (RFC 768), TCP segment structure and options (RFC 9293), 3-way handshake and 4-way teardown, reliability and flow control (`rwnd`, BDP numericals), congestion control (Slow Start, AIMD, CUBIC, BBR), the 11-state TCP FSM and `TIME_WAIT` (`2 * MSL`), TCP vs. UDP trade-offs, and QUIC (RFC 9000).

## Contents
| # | Topic | Level | Interview Importance | Status |
| :-: | :--- | :--- | :--- | :---: |
| 00 | [Ports and Sockets](./00-ports-and-sockets.md) | Beginner | Editorial judgement: Core | Complete |
| 01 | [User Datagram Protocol (UDP)](./01-udp.md) | Beginner | Editorial judgement: Core | Complete |
| 02 | [TCP Segment and Header (RFC 9293)](./02-tcp-segment-and-header.md) | Intermediate | Editorial judgement: Core | Complete |
| 03 | [TCP Handshake and Teardown](./03-tcp-handshake-and-teardown.md) | Intermediate | Editorial judgement: Core | Complete |
| 04 | [TCP Reliability and Flow Control](./04-tcp-reliability-and-flow-control.md) | Intermediate | Editorial judgement: Core | Complete |
| 05 | [TCP Congestion Control](./05-tcp-congestion-control.md) | Intermediate | Editorial judgement: Core | Complete |
| 06 | [TCP States and TIME_WAIT](./06-tcp-states-and-time-wait.md) | Intermediate | Editorial judgement: Core | Complete |
| 07 | [TCP vs. UDP](./07-tcp-vs-udp.md) | Beginner | Editorial judgement: Core | Complete |
| 08 | [QUIC Overview (RFC 9000)](./08-quic-overview.md) | Advanced | Editorial judgement: Common | Complete |

## Learning Outcomes
- Demultiplex flows using 2-tuple (UDP) vs. 4-tuple/5-tuple (TCP) socket semantics and diagnose ephemeral port exhaustion.
- Compute UDP 16-bit 1's complement checksums and evaluate datagram overhead/efficiency.
- Parse RFC 9293 TCP headers, trace byte-level Sequence/ACK progression, and explain `MSS`, `Window Scale`, `SACK`, and `PAWS`.
- Trace the 3-way handshake (`SYN`/`SYN-ACK`/`ACK`), 4-way teardown (`FIN`/`ACK`), half-close, and SYN-cookie defenses.
- Calculate Bandwidth-Delay Product (BDP), max unscaled vs. scaled TCP throughput, and adaptive `RTO`.
- Trace `cwnd` and `ssthresh` across Slow Start, AIMD, Fast Retransmit/Recovery, CUBIC, and BBR.
- Diagnose production socket states (`TIME_WAIT` vs. `CLOSE_WAIT`) and `2 * MSL` port churn limits.
- Compare TCP, UDP, and QUIC (RFC 9000) across handshake RTTs, Head-of-Line blocking, and connection migration.

## Prerequisites
- [Module 02: Network Layer](../02-network-layer/README.md) (IPv4/IPv6 addressing, MTU, fragmentation, NAT)

## Next Module
- [Module 04: Application Layer](../04-application-layer/README.md)
