# Zoom & Google Meet: Real-Time Video Conferencing & WebRTC SFU (Real-World Case Study)

> A sub-150 ms interactive video conferencing platform routing millions of simultaneous RTP/UDP media streams via Selective Forwarding Units (SFUs), simulcast bitrates, and top-of-the-hour spike resilience.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [WebRTC, UDP & SFU/MCU](../01-networking-and-edge/README.md), [Consistent Hashing](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Backpressure & Load Shedding](../01-networking-and-edge/README.md) |
| **Time to Read** | 35–45 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [DOCUMENTED / INFERRED / OUR DESIGN](#18-documented--inferred--our-design)
19. [Sources & Further Reading](#19-sources--further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
- **1-on-1 & Group Meetings:** Support 2 to 1,000+ interactive participants (with active speaker + gallery view) and 10,000+ webinar viewers.
- **Screen Sharing & Audio/Video:** Low-latency camera video, high-resolution crisp screen sharing, and prioritized audio (always preserve audio over video).
- **Adaptive Quality (Simulcast / SVC):** Dynamically adjust each receiver's video resolution (1080p, 360p, 180p) based on their last-mile bandwidth and UI layout.
- **Meeting Controls & Recording:** Waiting rooms, mute-all, active-speaker detection, and cloud recording.

### Non-Functional Requirements
- **End-to-End Glass-to-Glass Latency:** < 150 ms intra-region (< 300 ms cross-continent).
- **Zero TCP Head-of-Line Blocking:** Media travels over **UDP (SRTP / QUIC)**, never TCP, except as a last-resort firewall fallback (TURN over TLS 443).
- **Packet Loss Tolerance:** Smooth audio/video up to 5% packet loss via Forward Error Correction (FEC) and jitter buffers.
- **Top-of-the-Hour Join Spikes:** Millions of meetings start simultaneously at `:00` and `:30` of every hour.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative** sizing estimates, not official Zoom or Google Meet internal metrics.

### Assumptions (Illustrative)
- **Peak Concurrent Participants:** 50 million participants across 5 million active meetings (avg 10/meeting).
- **Uplink per Participant (Simulcast):** ~1.5 Mbps (e.g., 720p + 360p + 180p layers + Opus audio).
- **Downlink per Participant (Gallery View):** ~2.4 Mbps (1 active speaker @ 1.5 Mbps + 3 gallery tiles @ 300 kbps each).
- **SFU Node Capacity:** 10 Gbps NIC at 70% safe utilization = **7 Gbps usable egress/SFU**.

### Bandwidth & Fleet Math
- **Total Media Ingress:**
  $$50 \times 10^6 \times 1.5 \text{ Mbps} = 75.0 \text{ Tbps}$$
- **Total Media Egress:**
  $$50 \times 10^6 \times 2.4 \text{ Mbps} = 120.0 \text{ Tbps}$$
- **SFU Nodes Required at Peak:**
  $$\frac{120.0 \text{ Tbps}}{7 \text{ Gbps/SFU}} \approx 17{,}143 \text{ SFU servers}$$
- **Packets Per Second (PPS) per SFU:**
  - Each 2,900-participant SFU forwards ~4 downlinks/user at ~100 pps/stream (50 fps $\times$ 2 packets/frame):
    $$2{,}900 \times 4 \times 100 \approx 1{,}160{,}000 \text{ pps/SFU}$$
  - *Takeaway:* Video SFUs are **network NIC & PPS-bound**, not disk-bound!

---

## 3. API Design

### 1. Create / Join Meeting (`POST /v1/meetings/{meeting_id}/join`)
- **Response:**
  ```json
  {
    "room_token": "jwt_...",
    "signaling_ws": "wss://sig-us-east.example.com/v1/ws",
    "ice_servers": [
      { "urls": "stun:stun.example.com:3478" },
      { "urls": "turn:turn.example.com:443?transport=tcp", "username": "...", "credential": "..." }
    ],
    "assigned_sfu": "sfu-iad-0421"
  }
  ```

### 2. WebRTC Signaling Protocol (Over WebSocket)
- `offer` / `answer` (SDP negotiation for DTLS-SRTP keys and codecs: Opus, VP9/H.264/AV1).
- `ice_candidate` (NAT traversal candidates).
- `layout_subscription` (Client tells SFU: *"Give me 720p for `user_A`, 180p for `user_B..E`, pause `user_F..Z`"*).

---

## 4. Data Model & Storage Choices

| Component | What It Stores | Engine | Why |
| :--- | :--- | :--- | :--- |
| **Meeting & Auth DB** | `meeting_id`, host, passcode hash, waiting room settings, participant ACLs | Sharded PostgreSQL / Spanner | Strongly consistent admission control and host permissions. |
| **Live Room State** | Active `meeting_id -> assigned_sfu_cluster`, participant list, mute state | In-memory Redis Cluster + Signaling Coordinator | Ephemeral; sub-millisecond reads during `:00` join storms. |
| **Media Streams** | Encrypted SRTP packets | **Never stored in DB** (forwarded in RAM by SFU) | Sub-150 ms latency; optional Recording Bot writes `.mp4`/`.webm` to Object Storage. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    P1[Participant A] <-->|WSS Signaling| SIG[Signaling Service]
    P2[Participant B] <-->|WSS Signaling| SIG
    SIG --> ROOM[(Room State / Redis)]
    P1 <-->|UDP SRTP / ICE| SFU1[SFU Edge Cluster A]
    P2 <-->|UDP SRTP / ICE| SFU2[SFU Edge Cluster B]
    SFU1 <-->|Private Backbone| SFU2
    SFU1 -->|Active Stream| REC[Cloud Recording Bot]
    REC --> S3[(Object Storage)]
```

**Legend:**
- **Signaling Service:** Handles SDP/ICE negotiation, mute state, and active-speaker metadata over WebSockets.
- **SFU (Selective Forwarding Unit):** Terminates DTLS-SRTP per participant, inspects only the RTP header (SSRC, sequence number, audio energy level), and forwards selected video/audio layers without decoding/re-encoding!
- **Cascaded SFUs:** For cross-region meetings or >200-person calls, SFUs cascade over a private backbone so Participant A in Tokyo and Participant B in London connect to local SFUs.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Mesh vs. MCU vs. SFU
| Architecture | How It Works | Bandwidth / CPU | Verdict |
| :--- | :--- | :--- | :--- |
| **P2P Mesh** | Every user sends video directly to every other user ($N-1$ uplinks). | Client uplink explodes ($O(N^2)$ connections). | Only works for 2–4 people. |
| **MCU (Multipoint Control Unit)** | Server decodes all $N$ streams, composites 1 grid video, and re-encodes. | Extreme server GPU/CPU cost; adds +100–200 ms encode latency. | Legacy/SIP systems or 100-tile mobile fallback. |
| **SFU (Chosen)** | Client sends **1 uplink** (with 2–3 simulcast layers); SFU forwards selected layers to each receiver. | Zero server video transcoding; low CPU, <10 ms forwarding overhead. | Industry standard (Zoom, Meet, Teams). |

### 6.2 Simulcast, SVC & Bandwidth Estimation (TWCC)
- **Simulcast / SVC:** Each sender encodes 3 resolutions simultaneously (180p, 360p, 720p) or a scalable VP9/AV1 SVC bitstream.
- **Receiver-Driven Selection:** If Participant B minimizes the window or has a 4x4 gallery grid, B's client tells the SFU to forward **only 180p** tiles—saving 80% of downlink bandwidth!
- **Last-Mile Congestion Control (Transport-Wide CC):** The SFU monitors packet arrival times on the receiver's downlink. If packet queueing delay rises, the SFU **immediately drops 720p -> 360p -> 180p -> audio-only** on the very next keyframe, protecting Opus audio (only ~32 kbps) at all costs.

### 6.3 Cascaded SFUs for Large & Global Meetings
- A single SFU handles ~200–500 participants in one meeting before its NIC/CPU saturates.
- **Cascading:** For a 1,000-person company all-hands or multi-continent call, **Edge SFUs** aggregate local participants and forward only the **active speakers** (top 5–10 streams) over a **Core/Bridge SFU** backbone to other Edge SFUs. Every participant's media stays on local UDP POPs, minimizing cross-ocean packet loss.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (50M concurrent)** | Regional SFU clusters with DPDK/kernel-bypass networking; Redis room registry; STUN/TURN fallback. |
| **10x (500M concurrent)** | Cascaded SFU trees for large meetings; pre-warmed SFU capacity pools ahead of `:00` / `:30` calendar boundaries; regional Signaling cells. |
| **100x (5B concurrent)** | Strict **Audio-First** degradation (cap video to 360p or active-speaker-only); convert >500-person interactive calls to **1-to-many LL-HLS / MoQ CDN broadcast** for passive viewers. |
| **Multi-Region** | Geo-DNS routes each user to their nearest Media POP; SFUs cascade over dedicated private fiber (AWS Global Accelerator / GCP Andromeda / Zoom private backbone) instead of public internet. |

---

## 8. Bottlenecks & Hot Spots

1. **Top-of-the-Hour Join Storm (`:00` and `:30`):** At 9:00:00 AM EST, 5 million meetings start within 60 seconds, creating a **10x–20x spike** in Signaling `join`, DTLS handshakes, and ICE checks.
   - *Mitigation:* Pre-scale Signaling & SFU pools **5 minutes before `:00` and `:30`** using predictive calendar-based scaling; offload DTLS handshake crypto to dedicated worker threads; cache ICE/TURN credentials.
2. **All-Hands "Unmute / Video-On" Stampede:** 1,000 attendees in a meeting turn on cameras simultaneously.
   - *Mitigation:* Server-enforced **Receiver-Side Pagination**—each client only receives video for the 9–16 tiles currently visible on screen (`Last-N` active speakers), never all 1,000 streams!
3. **Kernel Network Stack Overhead (1.16M pps/SFU):** Standard Linux `sendto`/`recvfrom` syscalls burn CPU at >500K pps.
   - *Mitigation:* Batch syscalls (`sendmmsg`/`recvmmsg`), `SO_REUSEPORT`, or kernel-bypass (DPDK / `io_uring`) on SFU media nodes.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (Global Event / Lockdown / ISP Outage Reroute):**
  - SFUs automatically cap max forwarded resolution from 1080p/720p down to **360p**.
  - Disable virtual backgrounds / server-side live transcription temporarily to free CPU.
- **100x Spike / SFU Pool Exhaustion:**
  - **Degradation Ladder:**
    1. Drop gallery view from 25 tiles to **4 tiles (active speaker + 3 recent)**.
    2. Disable incoming video for passive participants (**Audio-Only mode**).
    3. Shed 1080p/720p simulcast layers; forward only 180p + Opus audio.
    4. Route large meetings (>100 viewers) to CDN-backed HLS/DASH livestreaming (~3–5s latency) instead of real-time SFU.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **SFU Node Crash** | ~100–300 active meetings drop media | Missed Signaling heartbeat (<2s) | Signaling immediately assigns a healthy standby SFU and triggers **ICE Restart**; clients reconnect media in 1–3s. |
| **Corporate Firewall Blocks UDP** | User cannot connect to SFU | ICE UDP timeout (2s) | Client falls back to **TURN over TCP/TLS on port 443** (looks like HTTPS traffic). |
| **Cross-Atlantic Fiber Cut** | High packet loss (>10%) | TWCC / RTCP RR loss alarm | SFU cascades reroute over alternate backbone path; clients drop to 180p + Opus with FEC. |
| **Signaling Pod Crash** | New joins fail; existing UDP media continues! | Health check / WS disconnect | Existing SRTP media keeps flowing on SFUs; clients reconnect WS with jittered backoff to new Signaling pod. |

---

## 11. Consistency & Correctness Choices

- **Media Plane (Best-Effort, Ultra-Low Latency):** Never retransmit lost video packets if RTT > 100 ms (retransmitting stale frames causes jitter); rely on **FEC (Forward Error Correction)** and **PLI (Picture Loss Indication)** keyframes.
- **Control Plane (Consistent State):** Host mute-all, admit-from-waiting-room, and kick-user must be authoritative and reflected across all clients within <500 ms via Signaling sequence numbers.

---

## 12. Security & Abuse Prevention

- **DTLS-SRTP + Optional E2EE:** Media is encrypted hop-by-hop (Client <-> SFU) using DTLS-SRTP so the SFU can read RTP headers for forwarding. For sensitive calls, **End-to-End Encryption (E2EE / Insertable Streams / SFrame)** encrypts the video payload itself so even the SFU cannot see video frames.
- **Zoombombing Prevention:** Cryptographically random meeting IDs + passcodes + waiting rooms + rate-limited join attempts per IP.
- **TURN Relay Abuse:** TURN servers are open relays if misconfigured; require short-lived HMAC-signed ephemeral credentials (`TURN REST API`) and block RFC1918 private IPs to prevent SSRF.

---

## 13. Observability & SLOs

- **SLIs / SLOs:**
  - Join Success Rate: > 99.9%.
  - Audio Packet Loss (after FEC/PLC): < 0.5%.
  - Glass-to-Glass Latency: p95 < 150 ms intra-region.
  - **MOS (Mean Opinion Score):** Computed continuously per call from jitter, RTT, and packet loss.
- **Key Dashboards:** SFU NIC utilization & packet-drop rate, top-of-the-hour Signaling join latency, TURN fallback percentage, and active-speaker switch latency.

---

## 14. Cost & Efficiency

- **Last-N Forwarding:** Never forward video streams for off-screen participants; in a 50-person call, forwarding only the top 9 visible tiles cuts egress by **>80%**.
- **Voice Activity Detection (VAD) & DTX:** When a participant is muted or silent, Opus Discontinuous Transmission (DTX) sends 1 tiny comfort-noise packet every few hundred milliseconds instead of 50 pps.
- **Private Backbone vs. Public Internet:** Peering at major IXPs and routing cascaded SFU traffic over private fiber reduces both packet loss and transit egress bills.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Media Topology** | Cascaded SFU | MCU or P2P Mesh | SFU avoids MCU transcoding cost/latency and scales past Mesh's 4-user limit, at the cost of higher client downlink for gallery view. |
| **Transport** | UDP (SRTP) + TURN/TLS fallback | WebSockets / TCP | TCP head-of-line blocking causes multi-second freezes on 1% packet loss; UDP drops stale frames gracefully. |
| **Large Webinars** | Hybrid (SFU for speakers + CDN HLS for viewers) | Pure SFU for 50,000 viewers | Saves thousands of SFUs; passive viewers accept 2–5s latency in exchange for infinite CDN scale. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why do video calls freeze for 5 seconds when forced onto TCP (TURN 443), whereas UDP just blurs briefly?</summary>

- **Answer:** TCP guarantees in-order reliable delivery. If 1 packet is lost, the OS kernel stalls delivery of *all subsequent packets* (Head-of-Line Blocking) until the lost packet is retransmitted, and TCP congestion control halves the send window. Over UDP/SRTP, the receiver skips the lost packet, uses FEC or requests a keyframe, and keeps real-time audio/video moving.

</details>

<details>
<summary>2. How does "Active Speaker" detection work without the SFU decoding 50 audio streams?</summary>

- **Answer:** **RFC 6464 (Client-to-Mixer Audio Level Indication):** The client's Opus encoder includes a 1-byte **RTP header extension** containing the current audio energy level (in dBov). The SFU reads this unencrypted header byte in nanoseconds without decrypting or decoding the audio payload!

</details>

<details>
<summary>3. What happens if a participant's SFU node crashes mid-meeting?</summary>

- **Answer:** The Signaling Service detects the SFU heartbeat timeout (<2s), allocates a fresh SFU, and sends an `ice_restart` + new SDP offer to affected clients. Clients keep their UI open and re-establish SRTP media in ~1–3 seconds without re-joining the meeting room.

</details>

<details>
<summary>4. How do you support 1080p crisp screen sharing when a user has a weak 1 Mbps connection?</summary>

- **Answer:** Screen sharing has **high spatial resolution, low frame rate** (slides/code don't move 30 times/sec). The client encodes screen share at **1080p @ 5 fps** instead of 30 fps, using the same ~400 kbps budget as 360p camera video, keeping text razor-sharp.

</details>

<details>
<summary>5. Why do millions of meetings fail at 9:00:00 AM if you rely only on reactive Kubernetes HPA?</summary>

- **Answer:** Top-of-the-hour spikes happen in **10–30 seconds**, faster than reactive CPU-based HPA (which takes 2–5 minutes to scrape metrics, spin up pods, and pass readiness probes). Video platforms use **predictive calendar-aware pre-scaling** 5–10 minutes before `:00` and `:30` plus warm standby pools.

</details>

<details>
<summary>6. Can End-to-End Encryption (E2EE) still work with an SFU and Simulcast?</summary>

- **Answer:** Yes! Using **WebRTC Insertable Streams (SFrame)**, the client encrypts the *media frame payload* with a shared meeting key, while leaving the **RTP headers and simulcast layer metadata** readable by the SFU. The SFU can still route packets and switch 720p -> 180p without ever decrypting the video!

</details>

---

## 17. Strong vs Weak Interview Answer

| Dimension | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Protocol** | "Stream video over WebSockets or HTTP." | Explains WebRTC, UDP/SRTP, ICE/STUN/TURN, and why TCP HoL blocking ruins real-time media. |
| **Topology** | "Peer-to-peer WebRTC between all users." | Compares Mesh vs. MCU vs. **Cascaded SFU**, Simulcast/SVC, `Last-N` forwarding, and RFC 6464 active-speaker headers. |
| **Spikes** | "Autoscale on CPU." | Identifies `:00`/`:30` top-of-the-hour join storms, NIC/PPS bottlenecks, predictive pre-scaling, and audio-first degradation. |

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

### DOCUMENTED (Verified Public Sources)
- **WebRTC SFU, Simulcast & Cascading:** Google Meet / Jitsi / LiveKit / Zoom engineering talks document SFU architectures using Simulcast/SVC, RFC 6464 audio-level RTP header extensions, and cascaded edge-to-core SFUs for large meetings.
- **WebRTC Insertable Streams / E2EE:** W3C WebRTC Encoded Transform / SFrame (2020–2024) documents frame-level E2EE compatible with SFU header inspection.
- **Zoom's Cloud + Private Backbone & Multimedia Routers:** Zoom's public security & architecture whitepapers (2020) document Multimedia Routers (SFU-style) and Zone Controllers for signaling/routing.

### INFERRED (Engineering Deductions)
- Predictive pre-scaling ahead of `:00` and `:30` calendar boundaries is required because reactive CPU autoscaling is too slow for top-of-the-hour join storms.
- Large-meeting viewer overflow (>500 passive participants) transitions from interactive SFU to CDN-backed HLS/LL-HLS/MoQ.

### OUR DESIGN (First-Principles Design in This Note)
- The illustrative capacity math (50M concurrent, 75 Tbps ingress, 120 Tbps egress, 17,143 SFUs, 1.16M pps/SFU) and 4-step degradation ladder are **our first-principles design**.

---

## 19. Sources & Further Reading
- [WebRTC for the Curious](https://webrtcforthecurious.com/)
- [RFC 6464: Client-to-Mixer Audio Level Indication](https://datatracker.ietf.org/doc/html/rfc6464)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Spotify Audio Streaming & Playlists](./22-spotify-audio-streaming-and-playlists.md) | [Module Index](./README.md) | [Next: Slack & Discord Real-Time Channels](./24-slack-and-discord-real-time-channels.md)
