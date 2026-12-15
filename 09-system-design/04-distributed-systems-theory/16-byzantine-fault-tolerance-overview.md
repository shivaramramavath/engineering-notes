# Byzantine Fault Tolerance (BFT) Overview

> Consensus when nodes can **lie, forge messages, or collude** ($3f + 1$ nodes vs. $2f + 1$ for crash faults)—why $O(N^2)$ message complexity makes BFT unsuitable for internal datacenters under 10x–100x load.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory / Reliability |
| **Level** | Advanced |
| **Prerequisites** | [04-consensus-and-replication.md](./04-consensus-and-replication.md), [15-quorums-sloppy-quorums-and-read-repair.md](./15-quorums-sloppy-quorums-and-read-repair.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists

Distributed consensus algorithms fall into two fault models:
1. **Crash Fault Tolerance (CFT — Raft, Paxos, ZooKeeper):** Nodes fail only by **stopping** (crashing or dropping packets). They never lie or send conflicting messages to different peers. Requires **$N = 2f + 1$** nodes to tolerate $f$ crashed nodes.
2. **Byzantine Fault Tolerance (BFT — PBFT, HotStuff, Tendermint):** Nodes can fail **arbitrarily**—sending contradictory votes to different peers (equivocation), forging data, stalling selectively, or colluding maliciously. Requires **$N = 3f + 1$** nodes to tolerate $f$ Byzantine nodes.

---

## 2. Intuition & Mental Model

**The Byzantine Generals Problem (Lamport, Shostak, Pease, 1982):**
Several generals surround a city and must agree on `ATTACK` or `RETREAT` via messengers. Some generals (or messengers) are **traitors** who tell General A *"Attack"* and General B *"Retreat"* to cause a split defeat.

**Why $3f + 1$ instead of $2f + 1$?**
Suppose $N = 3$ and $f = 1$ traitor:
- General 1 says `ATTACK`, General 2 says `RETREAT`, and General 3 (traitor) tells General 1 `ATTACK` and General 2 `RETREAT`.
- General 1 sees `(2 ATTACK, 1 RETREAT)` and attacks; General 2 sees `(1 ATTACK, 2 RETREAT)` and retreats! **3 nodes cannot tolerate 1 traitor.**
- With **$N = 3f + 1 = 4$** nodes and $f = 1$ traitor:
  - A quorum size is $N - f = 2f + 1 = 3$.
  - Any two quorums of size $2f + 1$ intersect in at least $(2f+1) + (2f+1) - (3f+1) = \mathbf{f + 1}$ nodes. Since at most $f$ nodes are traitors, **at least 1 honest node** is in the intersection and catches any lie!

---

## 3. How It Works Inside

**PBFT (Practical Byzantine Fault Tolerance — Castro & Liskov, 1999)** reaches consensus in a **three-phase all-to-all broadcast** (after a signed client request):

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Primary
    participant R1 as Replica 1
    participant R2 as Replica 2
    participant R3 as Replica 3 (Faulty)

    C->>P: Request (signed)
    P->>R1: Pre-Prepare
    P->>R2: Pre-Prepare
    P->>R3: Pre-Prepare
    Note over P,R3: Prepare Phase: All-to-All O(N^2)
    R1->>P: Prepare
    R1->>R2: Prepare
    R2->>P: Prepare
    R2->>R1: Prepare
    Note over P,R3: Commit Phase: All-to-All O(N^2)
    P->>R1: Commit
    R1->>R2: Commit
    R2->>R1: Commit
    P-->>C: Reply (f+1 matching)
```

*Legend: `Pre-Prepare` proposes order ($O(N)$), `Prepare` proves no equivocation within a view ($O(N^2)$), `Commit` guarantees durability across view changes ($O(N^2)$). Client waits for $f+1$ matching signed replies.*

---

## 4. Worked Math / Estimation / Simulation

### CFT ($2f+1$) vs. BFT ($3f+1$) Scaling
Comparing message count per consensus round for **Raft (CFT)** ($2(N-1)$ messages) vs. **PBFT (BFT)** ($2N(N-1) + (N-1)$ messages across Pre-Prepare, Prepare, Commit):

| Max Faults ($f$) | CFT Nodes ($2f+1$) | Raft Messages/Round | BFT Nodes ($3f+1$) | PBFT Messages/Round | PBFT / Raft Ratio |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1` | `3` | `4` | `4` | `27` | `6.8x` |
| `3` | `7` | `12` | `10` | `189` | `15.8x` |
| `10` | `21` | `40` | `31` | `1,890` | `47.3x` |
| `33` | `67` | `132` | `100` | `19,899` | **`150.8x`** |

**Takeaway:** At `100` validators, PBFT sends **`19,899` messages** (each requiring cryptographic signature verification!) for *one* consensus round. Linear-BFT protocols like **HotStuff** reduce this from $O(N^2)$ to $O(N)$ per phase using threshold signatures routed through a leader, at the cost of extra latency hops.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (`N = 4`, low TPS):** PBFT completes in `< 10 ms` on a LAN; `27` messages/round is trivial.
- **10x (Higher TPS or `N = 31` nodes):**
  - **What saturates first:** CPU from **cryptographic signature verification** (`Ed25519` / `BLS`) and $O(N^2)$ NIC packet rate (`1,890` messages/round).
  - **Adaptation:** Batch hundreds of transactions into a single consensus block/proposal so the $O(N^2)$ overhead is amortized across the batch.
- **100x (`N = 100+` nodes or 100x transaction spike):**
  - **What saturates first:** Network and CPU completely collapse under $O(N^2)$ broadcast storms (`~20k` msgs/block).
  - **Adaptation:** Switch from all-to-all PBFT to **leader-aggregated threshold signatures (HotStuff)** ($O(N)$), or **Proof-of-Stake committee sampling** (only a rotating committee of ~30–100 nodes votes), or offload execution off-chain (rollups).

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **O(N²) Broadcast Meltdown (10x–100x)** | Consensus stalls; packet drops cause view-change timeouts | All-to-all `Prepare` + `Commit` saturates NICs under high TPS or large $N$ | Batch proposals; use $O(N)$ **HotStuff** / threshold signatures; keep committee $N \le 31$ |
| **Malicious Primary Stall (View-Change Storm)** | Primary silently drops client requests or delays proposals | Byzantine leader exploits timeout windows | Bounded view-change timeouts + round-robin leader rotation (Tendermint/HotStuff) |
| **Sybil Attack (Open Networks)** | Attacker spins up 1,000 fake nodes to exceed $f < N/3$ | Permissionless network lacks identity scarcity | Gate membership via **Proof-of-Work** or **Proof-of-Stake** (financial cost per vote) |
| **Silent Bit-Flip / Buggy Firmware** | Corrupt state propagates in a CFT cluster | Hardware ECC/NIC corruption looks like a "Byzantine" fault | Use end-to-end **CRC32C / SHA-256 checksums** in CFT (Raft/Kafka) — far cheaper than BFT! |

---

## 7. Trade-Offs & Alternatives

| Option | Fault Model | Min Nodes ($f$ faults) | Message Complexity | Best When |
| :--- | :--- | :--- | :--- | :--- |
| **CFT (Raft / Paxos / KRaft)** | Crash-stop only | $2f + 1$ | $O(N)$ | **99.9% of backend systems** inside trusted datacenters |
| **PBFT (Classic BFT)** | Arbitrary / Malicious | $3f + 1$ | $O(N^2)$ | Small permissioned consortia (`4–20` nodes) needing instant finality |
| **HotStuff / Tendermint** | Arbitrary / Malicious | $3f + 1$ | $O(N)$ (threshold sigs) | Permissioned/PoS blockchains (`30–150` validators) |
| **Nakamoto (PoW Longest Chain)** | Arbitrary (51% hashpower) | $> 50\%$ honest compute | Gossip $O(1)$ per node | Permissionless, open-membership networks (Bitcoin); slow probabilistic finality |

---

## 8. When to Use (and When NOT to Use)

**Use BFT when:**
- Nodes span **mutually untrusted organizations** (e.g., cross-bank settlement, permissioned/PoS blockchains, multi-party supply-chain ledgers).
- Safety-critical aerospace/avionics voting where radiation-induced bit flips or sensor lies must be tolerated (e.g., SpaceX / Boeing flight computers).

**Do NOT use BFT when:**
- You control all servers in your own cloud/datacenter! Inside a single organization, **CFT (Raft/Paxos) + TLS + end-to-end checksums** gives 10x–100x higher throughput at a fraction of the hardware and latency cost.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does BFT require $3f + 1$ nodes while Raft/Paxos (CFT) only requires $2f + 1$?</summary>

- **Concise Answer:** In CFT, if $f$ nodes are silent, the remaining $f + 1$ honest nodes form a strict majority. In BFT, $f$ nodes might *lie* rather than stay silent—you need $N - f$ responses to make progress when $f$ nodes are silent, and inside that $N - f$ quorum, honest nodes must outnumber the $f$ liars ($N - f - f > f \implies N \ge 3f + 1$).
- **Go Deeper:** Any two quorums of size $2f+1$ out of $3f+1$ overlap in $f+1$ nodes, guaranteeing at least 1 honest node witnesses both.
- **Common Trap:** Saying "$3f+1$ is just for extra redundancy"—it is a strict mathematical lower bound proved by Lamport et al. (1982) for asynchronous/partially synchronous BFT.
</details>

<details>
<summary>2. [Intermediate] Why don't Google Spanner, etcd, or Kafka KRaft use PBFT instead of Paxos/Raft?</summary>

- **Concise Answer:** Because all nodes inside a company's datacenter are **trusted** (non-malicious). BFT's $3f+1$ hardware overhead, $O(N^2)$ message cost, and cryptographic signature verification would cripple throughput for zero practical benefit.
- **Go Deeper:** Accidental hardware corruption (bit flips) is handled much more cheaply with **CRC32C/SHA-256 checksums** and **TLS** on top of Raft/Paxos.
- **Common Trap:** Recommending blockchain/BFT for an internal microservice ledger or database where a single organization owns all nodes.
</details>

<details>
<summary>3. [Curveball] What happens to a PBFT cluster if you scale it from `N = 4` to `N = 100` nodes?</summary>

- **Concise Answer:** Per-round messages explode from `27` to **`19,899`** ($O(N^2)$), saturating network bandwidth and CPU signature verification.
- **Go Deeper:** To scale BFT to `100+` validators, modern systems use **HotStuff** (pipelined leader-aggregated threshold signatures, reducing messages to $O(N)$) or elect a smaller rotating committee.
- **Common Trap:** Assuming BFT scales horizontally like gossip or stateless web servers—adding consensus validators *decreases* throughput.
</details>

<details>
<summary>4. [Advanced] How does PBFT prevent a malicious Primary from stalling the cluster forever?</summary>

- **Concise Answer:** Replicas run a **view-change timer** on pending client requests; if the Primary fails to make progress within the timeout, $2f + 1$ replicas vote to trigger a **View Change** and rotate leadership to the next replica.
- **Go Deeper:** Exponentially increasing view-change timeouts ensures that even under network delays (partial synchrony), replicas eventually overlap in the same view long enough to commit.
- **Common Trap:** Thinking a static leader can be used in BFT—a Byzantine leader can censor or stall transactions unless view-change rotation exists.
</details>

---

## 10. Further Reading
- [Lamport, Shostak, Pease, "The Byzantine Generals Problem" (ACM TOPLAS 1982)](https://lamport.azurewebsites.net/pubs/byz.pdf)
- [Castro & Liskov, "Practical Byzantine Fault Tolerance" (OSDI 1999)](https://pmg.csail.mit.edu/papers/osdi99.pdf)
- [Yin et al., "HotStuff: BFT Consensus with Linearity and Responsiveness" (PODC 2019)](https://arxiv.org/abs/1803.05069)
- [Module 05: Messaging & Streaming](../05-messaging-and-streaming/README.md)

---

**Navigation:** [Prev: Quorums, Sloppy Quorums & Read Repair](./15-quorums-sloppy-quorums-and-read-repair.md) | [Module Index](./README.md) | [Next: Module 05 — Messaging & Streaming](../05-messaging-and-streaming/README.md)
