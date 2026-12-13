# Module 01: Physical and Data Link

> **Scope:** Physical encoding and transmission media, Layer 2 framing, error detection (parity, checksum, CRC), error correction (Hamming), sliding-window ARQ, MAC protocols (ALOHA, CSMA/CD, CSMA/CA), Ethernet switching, VLANs/STP, and ARP.

---

## Contents

| # | Topic | Level | Interview Importance | Status |
| :---: | :--- | :--- | :--- | :--- |
| 00 | [Encoding and Transmission Media](./00-encoding-and-media.md) | Beginner | Editorial judgement: Common | Complete |
| 01 | [Framing and Error Detection](./01-framing-and-error-detection.md) | Intermediate | Editorial judgement: Core | Complete |
| 02 | [Error Correction and Hamming Code](./02-error-correction-hamming.md) | Intermediate | Editorial judgement: Common | Complete |
| 03 | [Flow Control and ARQ](./03-flow-control-and-arq.md) | Intermediate | Editorial judgement: Core | Complete |
| 04 | [MAC and Multiple Access](./04-mac-and-multiple-access.md) | Intermediate | Editorial judgement: Core | Complete |
| 05 | [Ethernet and Switching](./05-ethernet-and-switching.md) | Beginner | Editorial judgement: Core | Complete |
| 06 | [VLANs (802.1Q) and STP](./06-vlan-and-stp.md) | Intermediate | Editorial judgement: Core | Complete |
| 07 | [Address Resolution Protocol (ARP)](./07-arp.md) | Beginner | Editorial judgement: Core | Complete |

---

## Learning Outcomes
After completing this module, you will be able to:
- Explain line coding (NRZ, Manchester, 4B/5B, PAM-4), baud vs bit rate, and Nyquist/Shannon limits.
- Perform bit/byte stuffing, 16-bit Internet checksums, and modulo-2 CRC polynomial division.
- Encode and decode single-bit errors using Hamming(7,4) and explain SECDED.
- Compute link utilization for Stop-and-Wait, Go-Back-N, and Selective Repeat ARQ.
- Contrast Pure/Slotted ALOHA, CSMA/CD (including minimum frame size), and CSMA/CA (including Hidden Node / RTS-CTS).
- Trace Ethernet switch CAM learning, 802.1Q VLAN tagging, STP loop prevention, and ARP resolution.

## Prerequisites
- [Module 00: Foundations](../00-foundations/README.md)

---
**Previous Module:** [Module 00: Foundations](../00-foundations/README.md)
