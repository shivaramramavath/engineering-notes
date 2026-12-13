# Computer Networks Interview Question Bank

> **Target Count:** 160 graded Q&As + 50 rapid-fire one-liners | **Editorial Importance:** [Editorial judgement: Core / Common / Advanced]

---

## 1. How to Structure Your Answer
1. **Direct Answer First:** State the definition, protocol, or outcome in 1–2 crisp sentences.
2. **Mechanism:** Explain how it works internally (headers, handshake steps, state transitions, or a concrete numerical example).
3. **Trade-Offs ("It Depends"):** Name the deciding factors, failure modes, and edge cases (latency vs. throughput, security vs. overhead, stateful vs. stateless).

---

## 2. Rapid-Fire One-Liners

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 1 | How many layers are in the OSI model vs. TCP/IP model? | 7 layers in OSI; 4 (or 5-layer hybrid) in TCP/IP. |
| 2 | What is the PDU name at Layers 2, 3, and 4? | Layer 2 = Frame, Layer 3 = Packet/Datagram, Layer 4 = Segment (TCP) / Datagram (UDP). |
| 3 | Which OSI layer does a switch operate at vs. a router? | Standard switch = Layer 2 (MAC); router = Layer 3 (IP). |
| 4 | What is the size of a MAC address vs. an IPv4 vs. an IPv6 address? | MAC = 48 bits (6 B); IPv4 = 32 bits (4 B); IPv6 = 128 bits (16 B). |
| 5 | What is the standard Ethernet MTU? | 1,500 bytes (payload excluding 14 B header + 4 B FCS). |
| 6 | What does ARP do? | Resolves a local IPv4 address to its Layer-2 MAC address via broadcast. |
| 7 | What replaces ARP in IPv6? | Neighbor Discovery Protocol (NDP) using ICMPv6 multicast. |
| 8 | Why does Wi-Fi use CSMA/CA instead of CSMA/CD? | Radios are half-duplex on the same channel and cannot reliably detect collisions while transmitting. |
| 9 | What is the minimum and maximum size of an IPv4 header? | 20 bytes minimum (IHL=5) up to 60 bytes with options (IHL=15). |
| 10 | What is the size of an IPv6 base header? | Fixed 40 bytes (options move to extension headers). |
| 11 | What is the loopback IPv4 range and IPv6 loopback address? | `127.0.0.0/8` in IPv4; `::1` in IPv6. |
| 12 | What are the three RFC 1918 private IPv4 ranges? | `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. |
| 13 | What is the APIPA / link-local IPv4 range? | `169.254.0.0/16` (used when DHCP fails; also cloud metadata `169.254.169.254`). |
| 14 | How many usable hosts are in a `/26` subnet? | $2^6 - 2 = 62$ usable hosts (59 in AWS/cloud VPCs). |
| 15 | What is the purpose of TTL in IPv4 (Hop Limit in IPv6)? | Prevents infinite routing loops by dropping packets when TTL reaches 0. |
| 16 | Which ICMP message does `traceroute` rely on from intermediate routers? | ICMP Time Exceeded (Type 11, Code 0). |
| 17 | What is the difference between OSPF and BGP? | OSPF is a link-state IGP inside an AS; BGP-4 (RFC 4271) is a path-vector EGP between ASes. |
| 18 | What port and protocol does BGP use? | TCP port 179. |
| 19 | What is the DORA sequence in DHCP? | Discover, Offer, Request, Acknowledge (over UDP 67/68). |
| 20 | What is the size of a UDP header? | Fixed 8 bytes (Src Port, Dst Port, Length, Checksum). |
| 21 | What is the minimum size of a TCP header? | 20 bytes (without options). |
| 22 | Which RFC defines modern TCP? | RFC 9293 (obsoletes RFC 793). |
| 23 | How many RTTs does a TCP 3-way handshake add before data? | 1 RTT (`SYN` -> `SYN-ACK` -> `ACK` + data). |
| 24 | Why does `TIME_WAIT` last $2 \times \text{MSL}$? | To let delayed segments expire and ensure the peer received the final `ACK`. |
| 25 | What does a large number of `CLOSE_WAIT` sockets indicate? | Local application bug: it received `FIN` from the peer but hasn't called `close()`. |
| 26 | What is the difference between TCP flow control and congestion control? | Flow control (`rwnd`) protects the receiver's buffer; congestion control (`cwnd`) protects the network. |
| 27 | What transport protocol does QUIC (RFC 9000) run over? | UDP (typically port 443), integrating TLS 1.3 and multiplexed streams. |
| 28 | What is the default port for HTTP vs. HTTPS? | TCP 80 for HTTP; TCP 443 (and UDP 443 for HTTP/3) for HTTPS. |
| 29 | What is the key performance gain of HTTP/2 (RFC 9113) over HTTP/1.1? | Binary framing, header compression (HPACK), and multiplexing over a single TCP connection. |
| 30 | How does HTTP/3 (RFC 9114) improve on HTTP/2? | Runs over QUIC (UDP), eliminating TCP-level head-of-line blocking and merging transport+TLS handshakes. |
| 31 | What is the difference between HTTP `401` and `403`? | `401` = unauthenticated (who are you?); `403` = authenticated but unauthorized (not allowed). |
| 32 | What is the difference between HTTP `502` and `504`? | `502` = invalid/closed upstream response; `504` = upstream timed out. |
| 33 | How many RTTs does a standard TLS 1.3 (RFC 8446) handshake take? | 1 RTT (with optional 0-RTT early data on resumption). |
| 34 | What is SNI in TLS? | Server Name Indication—sends the target hostname in `ClientHello` so the server picks the right cert. |
| 35 | What DNS record maps a hostname to an IPv6 address? | `AAAA` record (`A` is for IPv4). |
| 36 | Why can't a DNS `CNAME` coexist with other records at the zone apex? | RFC 1034 forbids `CNAME` at the apex because it would conflict with mandatory `NS` and `SOA` records. |
| 37 | What port does SSH use vs. Telnet? | SSH = TCP 22 (encrypted); Telnet = TCP 23 (cleartext). |
| 38 | What is the difference between WebSockets and SSE? | WebSockets are full-duplex bidirectional; Server-Sent Events (SSE) are server-to-client unidirectional over HTTP. |
| 39 | What is the difference between L4 and L7 load balancing? | L4 routes by IP/port without inspecting payload; L7 terminates TLS/HTTP and routes by URL/headers. |
| 40 | Is NAT a security feature? | No—NAT provides address translation, not authentication, encryption, or packet inspection (firewalls do that). |
| 41 | What is the difference between a stateful and stateless firewall? | Stateful tracks active connection tables (`SYN`/`ESTABLISHED`); stateless inspects each packet independently. |
| 42 | What is the difference between IDS and IPS? | IDS passively detects and alerts on threats; IPS sits inline and actively drops/blocks them. |
| 43 | What is the difference between VPN IPsec Tunnel mode and Transport mode? | Tunnel mode encrypts the entire original IP packet with a new outer IP header; Transport mode encrypts only the payload. |
| 44 | What does SDN separate? | The network control plane (decisions) from the data plane (packet forwarding). |
| 45 | What does NFV virtualize? | Network appliances (firewalls, load balancers, routers) into software VNFs/CNFs on commodity servers. |
| 46 | In a cloud VPC, are Security Groups stateful or stateless? | Security Groups are stateful; Network ACLs (NACLs) are stateless. |
| 47 | Is VPC Peering transitive? | No—if A peers with B and B with C, A cannot reach C without direct peering or a Transit Gateway. |
| 48 | What transport does MQTT use vs. CoAP? | MQTT uses TCP (pub-sub, 2 B min header); CoAP uses UDP (REST, 4 B min header). |
| 49 | In `curl`, what does `Connection refused` mean vs. `Connection timed out`? | Refused = target sent TCP `RST` (no listener); Timed out = `SYN` silently dropped by firewall/dead host. |
| 50 | What is Bandwidth-Delay Product (BDP)? | $\text{Bandwidth} \times \text{RTT}$; the amount of unacknowledged data in flight needed to fill a link. |

---

## 3. Questions by Topic & Difficulty

### Topic 1: Foundations, Layering & Delays (Q1–Q15)

<details>
<summary>1. [Basic] What is the difference between the OSI 7-layer model and the TCP/IP model?</summary>

- **Concise Answer:** The OSI model is a conceptual 7-layer reference framework (Physical, Data Link, Network, Transport, Session, Presentation, Application). The TCP/IP model is the practical 4-layer (or 5-layer hybrid) suite used on the Internet, merging Session and Presentation into the Application layer.
- **Go Deeper:** While OSI is used universally as a vocabulary ("Layer 2 switch", "Layer 7 proxy"), real protocols like HTTP/TLS don't map cleanly to separate Session/Presentation layers.
- **Likely Follow-Up:** Which layer handles encryption in OSI vs. TCP/IP? (Presentation in OSI; Application/TLS above Transport in TCP/IP.)
- **Common Trap:** Claiming the Internet actually runs the OSI protocol stack; it runs TCP/IP.
</details>

<details>
<summary>2. [Basic] Explain encapsulation and decapsulation as data moves down and up the stack.</summary>

- **Concise Answer:** Encapsulation wraps application data with a Transport header (segment), then a Network IP header (packet), then a Data Link header and trailer (frame) as it moves down the sender's stack. Decapsulation reverses the process at the receiver, stripping each header at its matching layer.
- **Go Deeper:** Each layer treats the entire upper-layer PDU as opaque payload bytes, enabling independent evolution of protocols (e.g., running IPv6 over Ethernet or Wi-Fi).
- **Likely Follow-Up:** Where is the trailer added? (Only at Layer 2 Data Link—the Ethernet FCS checksum.)
- **Common Trap:** Saying routers decapsulate all the way up to Layer 7; standard routers only decapsulate up to Layer 3.
</details>

<details>
<summary>3. [Basic] Compare circuit switching and packet switching.</summary>

- **Concise Answer:** Circuit switching reserves a dedicated end-to-end physical path for the entire call duration (guaranteed bandwidth, zero queuing delay, wasted capacity during silence). Packet switching breaks data into independent packets that share links dynamically via statistical multiplexing, maximizing utilization at the cost of variable queuing delay.
- **Go Deeper:** Traditional PSTN voice used circuit switching; the Internet uses packet switching.
- **Likely Follow-Up:** Which one handles bursty web traffic better? (Packet switching, because idle users consume zero link capacity.)
- **Common Trap:** Saying packet switching always guarantees lower latency; circuit switching has deterministic latency once established, while packet switching can queue.
</details>

<details>
<summary>4. [Basic] What are the four components of nodal delay?</summary>

- **Concise Answer:** Total nodal delay is the sum of **processing delay** (checking headers/checksums), **queuing delay** (waiting in a router's output buffer), **transmission delay** ($L/R$, pushing bits onto the link), and **propagation delay** ($d/s$, signal travel time across the medium).
- **Go Deeper:** Processing and propagation are usually constant for a given path, whereas queuing delay varies wildly with network congestion.
- **Likely Follow-Up:** Which delay depends on packet size? (Transmission delay $L/R$.)
- **Common Trap:** Confusing transmission delay (rate-dependent) with propagation delay (distance-dependent).
</details>

<details>
<summary>5. [Basic] Differentiate between a hub, a Layer-2 switch, and a Layer-3 router.</summary>

- **Concise Answer:** A Layer-1 hub blindly repeats electrical signals out all ports (one collision domain, one broadcast domain). A Layer-2 switch learns MAC addresses to forward frames only to the target port (separate collision domains per port, shared broadcast domain). A Layer-3 router routes IP packets between networks and separates broadcast domains.
- **Go Deeper:** VLANs on a Layer-2 switch split a single physical switch into multiple isolated broadcast domains.
- **Likely Follow-Up:** Does a switch drop broadcast frames? (No, it floods broadcasts to all ports in the same VLAN.)
- **Common Trap:** Saying switches break up broadcast domains; only routers (or VLAN boundaries) do.
</details>

<details>
<summary>6. [Intermediate] How do you calculate Bandwidth-Delay Product (BDP), and why does it matter?</summary>

- **Concise Answer:** $\text{BDP} = \text{Bandwidth (bps)} \times \text{RTT (s)}$. It represents how many bits can be "in flight" on a path before the first bit's acknowledgement returns. If a sender's TCP window is smaller than BDP, the link sits idle waiting for ACKs.
- **Go Deeper:** On a 1 Gbps link with 100 ms RTT, $\text{BDP} = 10^9 \times 0.1 = 100\text{ Mb} = 12.5\text{ MB}$. Standard 16-bit TCP receive windows (64 KB) would cap throughput at ~5.2 Mbps without TCP Window Scaling (RFC 7323).
- **Likely Follow-Up:** What TCP option enables windows > 64 KB? (Window Scale option negotiated in `SYN`/`SYN-ACK`.)
- **Common Trap:** Forgetting to convert bits to bytes or milliseconds to seconds when computing BDP.
</details>

<details>
<summary>7. [Intermediate] Explain the difference between throughput and goodput.</summary>

- **Concise Answer:** Throughput is the total rate of bits successfully delivered over a link (including L2/L3/L4 headers and retransmissions). Goodput is the rate of *useful application-layer payload* bits delivered to the receiver, excluding protocol headers and retransmitted duplicates.
- **Go Deeper:** Under heavy packet loss, raw throughput might stay high due to retransmissions while goodput collapses.
- **Likely Follow-Up:** Why is 1 Gbps Ethernet goodput typically capped around ~940 Mbps for TCP? (Ethernet, IPv4, and TCP headers + inter-frame gaps consume ~6% overhead.)
- **Common Trap:** Assuming a 100 Mbps link gives 100 Mbps of file download speed.
</details>

<details>
<summary>8. [Intermediate] Why does a packet's propagation delay not depend on link bandwidth?</summary>

- **Concise Answer:** Propagation delay ($d/s$) depends only on physical distance $d$ and signal propagation speed $s$ ($\approx 2 \times 10^8\text{ m/s}$ in fiber/copper). Upgrading a transoceanic fiber from 1 Gbps to 100 Gbps shrinks transmission delay ($L/R$) by 100×, but the speed of light in glass stays unchanged.
- **Go Deeper:** This is why cross-continent RTT (~70 ms NYC–London) has a hard physical floor regardless of how much bandwidth you buy.
- **Likely Follow-Up:** How can you reduce propagation delay for users? (Move servers/caches closer to users via CDNs/Edge PoPs.)
- **Common Trap:** Thinking higher bandwidth reduces ping RTT on an uncongested link for tiny packets.
</details>

<details>
<summary>9. [Intermediate] What is statistical multiplexing, and what happens when bursty traffic exceeds link capacity?</summary>

- **Concise Answer:** Statistical multiplexing shares a single link among many bursty flows on demand rather than statically slicing it, relying on the fact that not all users transmit at peak simultaneously. When aggregate instantaneous demand exceeds link rate, excess packets queue in router buffers—and if buffers fill, packets are dropped (tail drop) or marked (ECN).
- **Go Deeper:** Over-sized buffers cause **bufferbloat**—inducing seconds of queuing latency under load without dropping packets to signal TCP congestion control.
- **Likely Follow-Up:** How do modern routers mitigate bufferbloat? (Active Queue Management like CoDel / FQ-CoDel / PIE.)
- **Common Trap:** Thinking bigger router buffers are always better.
</details>

<details>
<summary>10. [Intermediate] Compare simplex, half-duplex, and full-duplex communication.</summary>

- **Concise Answer:** Simplex allows one-way transmission only (e.g., radio broadcast). Half-duplex allows bidirectional communication, one direction at a time (e.g., Wi-Fi, walkie-talkie). Full-duplex allows simultaneous transmission and reception (e.g., switched Gigabit Ethernet).
- **Go Deeper:** Full-duplex Ethernet eliminates collisions completely, making CSMA/CD obsolete on modern switched networks.
- **Likely Follow-Up:** What happens if one side of an Ethernet link is forced to full-duplex and the other to half-duplex? (Duplex mismatch: massive late collisions and terrible throughput.)
- **Common Trap:** Thinking modern switched Ethernet still uses CSMA/CD.
</details>

<details>
<summary>11. [Advanced] Compare Nyquist's theorem and Shannon's capacity formula.</summary>

- **Concise Answer:** Nyquist's theorem ($C = 2B \log_2 M$) gives the theoretical maximum bitrate of a *noiseless* channel of bandwidth $B$ Hz with $M$ discrete signal levels. Shannon's theorem ($C = B \log_2(1 + \text{SNR})$) gives the absolute upper bound on error-free capacity over a *noisy* channel given its linear Signal-to-Noise Ratio (SNR).
- **Go Deeper:** To convert $\text{SNR}_{\text{dB}}$ to linear SNR, use $\text{SNR} = 10^{\text{SNR}_{\text{dB}}/10}$ (e.g., 30 dB = 1,000).
- **Likely Follow-Up:** Can you increase $M$ infinitely to get infinite bitrate? (No—noise blurs closely spaced levels, capping capacity at Shannon's limit.)
- **Common Trap:** Plugging decibels ($\text{dB}$) directly into Shannon's formula instead of converting to a linear ratio.
</details>

<details>
<summary>12. [Advanced] Why does Store-and-Forward switching add latency compared to Cut-Through switching?</summary>

- **Concise Answer:** Store-and-Forward receives the entire frame and verifies the 4-byte Ethernet FCS checksum before forwarding, adding one full frame transmission time ($L/R$) per switch hop. Cut-Through begins forwarding as soon as the 6-byte Destination MAC is read, cutting latency at the risk of forwarding corrupted frames.
- **Go Deeper:** Ultra-low-latency financial trading networks use Cut-Through switches, whereas enterprise/cloud networks use Store-and-Forward to drop bad frames early.
- **Likely Follow-Up:** What happens in Cut-Through if an incoming 1 Gbps frame must exit a 10 Gbps port? (It must buffer/store-and-forward anyway to match link speeds.)
- **Common Trap:** Ignoring FCS error propagation when praising Cut-Through switching.
</details>

<details>
<summary>13. [Basic] What is a collision domain vs. a broadcast domain?</summary>

- **Concise Answer:** A collision domain is a network segment where simultaneous transmissions can collide (all ports on a hub; each individual port on a full-duplex switch). A broadcast domain is the set of devices that receive a Layer-2 broadcast frame (`FF:FF:FF:FF:FF:FF`), bounded by routers or VLANs.
- **Go Deeper:** Excessive broadcast traffic (ARP, DHCP, mDNS) wastes CPU on every host in the broadcast domain, which is why large networks segment into smaller VLANs.
- **Likely Follow-Up:** How many collision and broadcast domains does a 24-port switch with 3 VLANs have? (24 collision domains, 3 broadcast domains.)
- **Common Trap:** Thinking a switch with 24 ports creates 24 broadcast domains by default.
</details>

<details>
<summary>14. [Intermediate] What is the difference between latency, jitter, and packet loss?</summary>

- **Concise Answer:** Latency is the time for a packet to travel from source to destination. Jitter is the *variance* in latency between consecutive packets. Packet loss is the percentage of packets that fail to arrive at the destination.
- **Go Deeper:** Real-time VoIP/video tolerates moderate steady latency (~100 ms) far better than high jitter (> 30 ms), which causes audio glitches unless absorbed by a jitter buffer.
- **Likely Follow-Up:** How does a jitter buffer work, and what is its trade-off? (It buffers incoming packets briefly to smooth playback, trading a small fixed delay increase for glitch-free audio.)
- **Common Trap:** Confusing high average latency with jitter.
</details>

<details>
<summary>15. [Advanced] Why do modern data centers use Spine-Leaf (Clos) topologies instead of traditional 3-tier trees?</summary>

- **Concise Answer:** Traditional 3-tier trees rely on Spanning Tree (STP) which blocks redundant links and creates bottlenecks for east-west (server-to-server) traffic. Spine-Leaf connects every Leaf switch to every Spine switch at Layer 3 using ECMP, giving predictable 2-hop latency, non-blocking east-west bandwidth, and horizontal scalability.
- **Go Deeper:** In a Spine-Leaf fabric, Leaf switches never connect directly to each other, and Spine switches never connect directly to each other.
- **Likely Follow-Up:** How does a Spine-Leaf fabric scale if you run out of ports? (Add more Leaf switches for ports, and more Spine switches for bisection bandwidth.)
- **Common Trap:** Running Layer-2 STP across a Spine-Leaf fabric instead of Layer-3 ECMP (with VXLAN/EVPN overlays).
</details>

---

### Topic 2: Physical & Data Link Layer (Q16–Q35)

<details>
<summary>16. [Basic] How does a Layer-2 Ethernet switch learn MAC addresses?</summary>

- **Concise Answer:** When a frame arrives on port $P$, the switch inspects the **Source MAC** and records `(Src MAC -> Port P)` in its MAC/CAM table with an aging timer. It then looks up the **Destination MAC**: if found, it forwards only out that port; if unknown (or broadcast/multicast), it floods out all other ports in that VLAN.
- **Go Deeper:** Unknown unicast flooding happens only until the destination replies, at which point the switch learns both MACs.
- **Likely Follow-Up:** What happens if a MAC table fills up (CAM overflow)? (The switch fails open by flooding all unicast frames like a hub—mitigated by Port Security.)
- **Common Trap:** Saying switches learn MACs from the *Destination* MAC field.
</details>

<details>
<summary>17. [Basic] What is the minimum and maximum payload size of a standard Ethernet II frame, and why?</summary>

- **Concise Answer:** Minimum payload is **46 bytes** (64-byte min frame including 14 B header + 4 B FCS); maximum payload is **1,500 bytes** (1,518-byte max frame, or 1,522 B with 802.1Q VLAN tag). The 64-byte minimum ensures a sender on legacy half-duplex CSMA/CD Ethernet can detect a collision before finishing transmission.
- **Go Deeper:** If an IP packet is smaller than 46 bytes (e.g., a 20-byte TCP ACK), Ethernet pads the frame with zero bytes up to 46 bytes.
- **Likely Follow-Up:** What are Jumbo Frames? (Non-standard Ethernet frames with ~9,000-byte MTU used inside data centers/SANs to reduce CPU interrupt overhead.)
- **Common Trap:** Forgetting that the 1,500-byte MTU excludes the 14-byte Ethernet header and 4-byte FCS.
</details>

<details>
<summary>18. [Basic] Explain how ARP works and what happens when a host's ARP cache is empty.</summary>

- **Concise Answer:** To map a local IPv4 address to a MAC address, a host broadcasts an **ARP Request** (`FF:FF:FF:FF:FF:FF`: "Who has IP X? Tell IP Y / MAC M"). Every host on the LAN receives it, and only the owner of IP X sends a unicast **ARP Reply** with its MAC address, which the sender caches.
- **Go Deeper:** **Gratuitous ARP** is an unsolicited broadcast announcing a host's own IP-to-MAC mapping (used for IP conflict detection and updating switches during HA failover).
- **Likely Follow-Up:** Can ARP cross a router? (No—ARP is Layer 2 broadcast and stops at the router; Proxy ARP is a special exception.)
- **Common Trap:** Saying ARP uses IP/UDP packets; ARP sits directly inside Ethernet frames (`EtherType 0x0806`).
</details>

<details>
<summary>19. [Basic] What is a VLAN (IEEE 802.1Q), and what is the difference between an access port and a trunk port?</summary>

- **Concise Answer:** A VLAN logically partitions a physical switch into isolated Layer-2 broadcast domains by inserting a 4-byte 802.1Q tag (12-bit VLAN ID, up to 4,094 usable VLANs). An **access port** carries untagged traffic for a single VLAN to end devices; a **trunk port** carries tagged traffic for multiple VLANs between switches or routers.
- **Go Deeper:** On a trunk port, the **Native VLAN** is transmitted untagged (best practice: set it to an unused VLAN ID to prevent VLAN hopping).
- **Likely Follow-Up:** How do two different VLANs communicate? (Through a Layer-3 router or L3 switch SVI—called Inter-VLAN routing.)
- **Common Trap:** Plugging a trunk port into a normal PC without VLAN tagging configured on the NIC.
</details>

<details>
<summary>20. [Basic] Why does Spanning Tree Protocol (STP / RSTP) exist?</summary>

- **Concise Answer:** Redundant Layer-2 switch links create physical loops. Because Ethernet frames have no TTL field, broadcast/unknown-unicast frames loop forever, multiplying exponentially into a **broadcast storm** that crashes the network. STP/RSTP elects a Root Bridge and puts redundant ports into a blocking state to form a loop-free tree.
- **Go Deeper:** Classic STP (802.1D) takes 30–50 seconds to converge after a link failure; **RSTP (802.1w)** converges in ~1–2 seconds via active proposal/agreement handshakes.
- **Likely Follow-Up:** How can you use redundant uplinks *without* RSTP blocking half your bandwidth? (Use LACP link aggregation / MLAG so RSTP sees one logical loop-free link.)
- **Common Trap:** Thinking switches decrement a TTL on Layer-2 frames.
</details>

<details>
<summary>21. [Intermediate] Compare CRC (Cyclic Redundancy Check) vs. Checksum vs. Hamming Code.</summary>

- **Concise Answer:** Checksums (used in IP/TCP/UDP) sum 16-bit words and detect simple errors quickly in software, but miss certain cancelling bit swaps. **CRC** (used in Ethernet FCS) uses modulo-2 polynomial division to detect all single-bit, double-bit, odd-number, and burst errors up to the generator degree. **Hamming Code** is an Error-Correcting Code (ECC) that can *correct* 1-bit errors (and detect 2-bit with SECDED) using redundant parity bits at powers of 2.
- **Go Deeper:** Ethernet uses CRC-32 for error *detection* (dropping bad frames) rather than ECC because retransmission at upper layers is cheaper than carrying ECC overhead on every frame.
- **Likely Follow-Up:** Does Ethernet retransmit a frame that fails CRC? (No—standard Ethernet silently drops it; Wi-Fi 802.11 or TCP handles retransmission.)
- **Common Trap:** Claiming CRC can correct arbitrary burst errors; in networking it is used for detection.
</details>

<details>
<summary>22. [Intermediate] Compare Stop-and-Wait, Go-Back-N (GBN), and Selective Repeat (SR) ARQ.</summary>

- **Concise Answer:** Stop-and-Wait sends 1 frame and waits for its ACK (terrible utilization on high-BDP links). Go-Back-N pipelines up to $W$ frames but retransmits the lost frame *and all subsequent frames* on loss. Selective Repeat buffers out-of-order frames at the receiver and retransmits *only* the specific lost frame(s).
- **Go Deeper:** For an $n$-bit sequence number space, GBN allows max window $W \le 2^n - 1$, whereas SR allows $W \le 2^{n-1}$ to prevent old/new sequence number wrap-around ambiguity.
- **Likely Follow-Up:** Which ARQ style does modern TCP with SACK resemble? (Selective Repeat!)
- **Common Trap:** Using $W = 2^n$ for Selective Repeat—causing receiver window overlap bugs.
</details>

<details>
<summary>23. [Intermediate] Why is Pure ALOHA max efficiency ~18.4% and Slotted ALOHA ~36.8%?</summary>

- **Concise Answer:** In Pure ALOHA, a station transmits whenever it has data; a frame of duration $T$ collides if any other station starts within a $2T$ vulnerable window, yielding $S = G e^{-2G}$ (max $1/2e \approx 18.4\%$ at $G=0.5$). Slotted ALOHA restricts starts to discrete slot boundaries, halving the vulnerable window to $T$ and doubling max efficiency to $1/e \approx 36.8\%$ at $G=1$.
- **Go Deeper:** Both are random-access protocols that degrade rapidly under overload without exponential backoff.
- **Likely Follow-Up:** How did CSMA improve on ALOHA? (By sensing the carrier before transmitting instead of transmitting blindly.)
- **Common Trap:** Confusing $1/2e$ (Pure) with $1/e$ (Slotted).
</details>

<details>
<summary>24. [Intermediate] What is bit stuffing vs. byte stuffing in Data Link framing?</summary>

- **Concise Answer:** Both prevent payload bytes from mimicking frame delimiters. **Byte stuffing** (used in PPP) inserts an escape byte (`0x7D`) before any payload byte matching the flag (`0x7E`) or escape byte. **Bit stuffing** (used in HDLC/USB) inserts a `0` bit after every five consecutive `1` bits in the payload so the `01111110` flag never appears inside data.
- **Go Deeper:** Ethernet avoids stuffing entirely by using a physical-layer preamble + Start Frame Delimiter (`10101011`) and an explicit Length/EtherType field + inter-frame gap.
- **Likely Follow-Up:** What is the receiver's rule when un-stuffing bits? (If it sees five `1`s followed by `0`, strip the `0`; if followed by `1`, it's a flag or abort.)
- **Common Trap:** Forgetting to also escape the escape character itself in byte stuffing.
</details>

<details>
<summary>25. [Intermediate] Explain Manchester encoding vs. NRZ, and why 1000BASE-T doesn't use Manchester.</summary>

- **Concise Answer:** NRZ (Non-Return-to-Zero) holds constant voltage for `1` and `0`, risking clock drift on long runs of identical bits. Manchester encoding guarantees a mid-bit transition for every bit (self-clocking), but requires double the baud rate (50% efficiency). Gigabit Ethernet (1000BASE-T) uses PAM-5 + 8B/10B-style scrambling over 4 wire pairs simultaneously to achieve 1 Gbps within copper bandwidth limits.
- **Go Deeper:** High-speed links (10G/100G) use **64b/66b** encoding (only ~3% overhead) instead of Manchester (100% overhead) or 8b/10b (25% overhead).
- **Likely Follow-Up:** What is the difference between baud rate and bit rate? (Baud rate = symbol changes per second; bit rate = baud rate × bits per symbol.)
- **Common Trap:** Assuming 1 Gbps Ethernet has a 1 GHz clock on a single wire.
</details>

<details>
<summary>26. [Intermediate] What is the difference between Single-Mode Fiber (SMF) and Multi-Mode Fiber (MMF), and twisted-pair Cat6 vs. Cat6a?</summary>

- **Concise Answer:** MMF has a wider core (~50 µm) supporting multiple light modes using cheaper LED/VCSEL optics for short data-center runs (< 300–550 m), limited by modal dispersion. SMF has a narrow core (~9 µm) using lasers for tens of kilometers. Cat6 supports 10 Gbps up to 55 m, while Cat6a supports 10 Gbps up to the full 100 m with better alien-crosstalk shielding.
- **Go Deeper:** Copper twisted pair uses differential signaling and twisting to cancel electromagnetic interference (EMI) and crosstalk.
- **Likely Follow-Up:** Why do transoceanic cables use SMF instead of copper? (Copper attenuation and weight make multi-kilometer runs impossible without dense repeaters.)
- **Common Trap:** Assuming Cat6a is faster than Cat6 at 10 meters; both run 10 Gbps at short distances, Cat6a extends the 10G distance limit to 100 m.
</details>

<details>
<summary>27. [Intermediate] How does ARP spoofing (ARP poisoning) work conceptually, and how do switches prevent it?</summary>

- **Concise Answer:** Because ARP is stateless and unauthenticated, an attacker on the same LAN can send forged ARP Replies claiming its own MAC owns the default gateway's IP, intercepting traffic (MitM). Enterprise switches prevent this with **DHCP Snooping** (building a trusted IP-to-MAC binding table) and **Dynamic ARP Inspection (DAI)** (dropping ARP replies that contradict the binding table).
- **Go Deeper:** Using encrypted protocols like TLS 1.3 and SSH protects confidentiality/integrity even on an untrusted LAN where ARP spoofing occurs.
- **Likely Follow-Up:** Why doesn't ARP use cryptographic signatures? (ARP was designed in 1982 for trusted local LANs with minimal CPU/memory.)
- **Common Trap:** Thinking a firewall at the Internet edge stops ARP spoofing inside the office LAN.
</details>

<details>
<summary>28. [Advanced] Compare Wi-Fi (802.11) CSMA/CA with RTS/CTS and hidden/exposed node problems.</summary>

- **Concise Answer:** Wireless nodes use CSMA/CA (DIFS + random backoff + mandatory L2 ACKs) because they cannot detect collisions while transmitting. When two nodes can't hear each other but both reach the AP (**hidden node**), **RTS/CTS** lets the AP broadcast a CTS frame so nearby nodes set their **NAV** timer and stay silent.
- **Go Deeper:** In the **exposed node problem**, Node B hears Node A transmitting to C and needlessly defers even though B's transmission to D wouldn't interfere at C or D.
- **Likely Follow-Up:** Why isn't RTS/CTS enabled for every tiny frame? (Sending RTS + CTS + SIFS gaps adds too much airtime overhead for small packets.)
- **Common Trap:** Thinking CSMA/CA completely eliminates collisions; two stations picking the same backoff slot still collide.
</details>

<details>
<summary>29. [Advanced] How does 5G NR differ from 4G LTE in RAN scheduling and Core architecture?</summary>

- **Concise Answer:** Both use centrally scheduled OFDMA resource blocks via base stations (eNodeB in 4G, gNodeB in 5G) rather than contention. 5G NR adds flexible subcarrier spacing (numerology) and massive MIMO beamforming for Sub-6 GHz and mmWave, while the 5G Core (5GC) adopts a cloud-native Service-Based Architecture with strict Control/User Plane Separation (AMF/SMF vs. UPF) and network slicing.
- **Go Deeper:** Placing a local UPF at the edge enables ultra-low-latency Mobile Edge Computing (MEC) without routing traffic back to a central data center.
- **Likely Follow-Up:** How does cellular handover preserve TCP sessions? (The UE's IP stays anchored at the PGW/UPF while RAN/core tunnels forward in-flight packets to the new cell.)
- **Common Trap:** Thinking 5G automatically means mmWave everywhere; most wide-area 5G uses Sub-6 GHz.
</details>

<details>
<summary>30. [Advanced] What is Hamming Distance, and how many bit errors can a code with Hamming Distance $d_{\min}$ detect vs. correct?</summary>

- **Concise Answer:** The Hamming Distance between two codewords is the number of bit positions in which they differ. A code with minimum Hamming Distance $d_{\min}$ can **detect** up to $d_{\min} - 1$ bit errors and **correct** up to $\lfloor (d_{\min} - 1) / 2 \rfloor$ bit errors.
- **Go Deeper:** Standard Hamming(7,4) has $d_{\min} = 3$: it can detect 2 errors OR correct 1 error. Adding an extra overall parity bit (SECDED) raises $d_{\min} = 4$, enabling 1-bit correction *and* 2-bit detection.
- **Likely Follow-Up:** Calculate parity bit positions for a 7-bit Hamming code. (Positions 1, 2, 4 — all powers of 2; data bits sit at 3, 5, 6, 7.)
- **Common Trap:** Trying to simultaneously correct 1 error AND detect 2 errors with $d_{\min} = 3$ (requires $d_{\min} = 4$).
</details>

<details>
<summary>31. [Basic] What is a MAC address, and how are OUI and unicast/multicast bits structured?</summary>

- **Concise Answer:** A MAC address is a 48-bit (6-byte) Layer-2 hardware identifier written in hex (e.g., `00:1A:2B:3C:4D:5E`). The first 24 bits are the OUI (Organizationally Unique Identifier assigned to the NIC vendor) and the last 24 bits are device-specific. Bit 0 of the first byte indicates Unicast (`0`) vs. Multicast (`1`), and Bit 1 indicates Globally Unique (`0`) vs. Locally Administered (`1`).
- **Go Deeper:** Virtual machines and mobile privacy features (MAC randomization) set the Locally Administered bit (`x2`, `x6`, `xA`, `xE` as the second hex nibble).
- **Likely Follow-Up:** What is the Layer-2 broadcast MAC address? (`FF:FF:FF:FF:FF:FF`.)
- **Common Trap:** Thinking MAC addresses are permanently unchangeable; OS drivers can spoof/override them easily.
</details>

<details>
<summary>32. [Intermediate] What is LACP (IEEE 802.3ad), and how does it distribute traffic across bundled links?</summary>

- **Concise Answer:** LACP bundles 2–8 physical Ethernet links into a single logical interface for higher aggregate bandwidth and link redundancy. To prevent out-of-order TCP packets, LACP hashes each packet's headers (Src/Dst MAC, IP, and/or Port) to pin an entire flow onto one physical member link.
- **Go Deeper:** Because hashing is per-flow, a single TCP transfer between two hosts will still max out at 1 physical link's speed, while 100 concurrent flows spread across all links.
- **Likely Follow-Up:** What happens if one cable in a 2×10G LACP bundle is unplugged? (LACP detects the loss via LACPDU timeouts or link-down and rehashes affected flows onto the surviving 10G link.)
- **Common Trap:** Claiming a 2×1G LACP bundle lets one single-stream `scp` transfer run at 2 Gbps.
</details>

<details>
<summary>33. [Intermediate] How does PPP (Point-to-Point Protocol) differ from Ethernet on WAN links?</summary>

- **Concise Answer:** Ethernet is a multi-access broadcast medium requiring 6-byte Src/Dst MAC addresses and ARP. PPP is strictly point-to-point between two peers—it needs no MAC addressing or ARP, uses Link Control Protocol (LCP) for link/MTU negotiation and authentication (PAP/CHAP), and Network Control Protocols (IPCP) to assign IP addresses.
- **Go Deeper:** PPPoE (PPP over Ethernet) encapsulates PPP inside Ethernet frames so DSL/fiber ISPs can authenticate subscribers and assign IPs over shared Ethernet access networks.
- **Likely Follow-Up:** Why does PPPoE reduce effective MTU from 1,500 to 1,492 bytes? (The PPPoE + PPP headers consume 8 bytes inside the 1,500-byte Ethernet payload.)
- **Common Trap:** Forgetting the 8-byte PPPoE MTU reduction when troubleshooting broadband VPNs.
</details>

<details>
<summary>34. [Advanced] Explain how Wi-Fi 6 (802.11ax) OFDMA and Target Wake Time (TWT) work.</summary>

- **Concise Answer:** Unlike Wi-Fi 5 where one station wins the whole channel at a time, Wi-Fi 6 **OFDMA** divides a 20/40/80 MHz channel into smaller frequency Resource Units (RUs) so the AP serves multiple users simultaneously in one transmission. **TWT** lets the AP and IoT/mobile clients agree on exact wake schedules so devices sleep between slots, saving battery and reducing contention.
- **Go Deeper:** Wi-Fi 6 also adds **BSS Coloring** (6-bit tag) so stations ignore weak co-channel frames from neighboring APs (spatial reuse).
- **Likely Follow-Up:** When does OFDMA help most vs. MU-MIMO? (OFDMA shines for many simultaneous small packets; MU-MIMO shines for a few simultaneous large payloads.)
- **Common Trap:** Confusing OFDMA (frequency/time subcarriers) with MU-MIMO (spatial antenna beams).
</details>

<details>
<summary>35. [Advanced] What is Go-Back-N's efficiency formula with window size $W$ and error rate $p$?</summary>

- **Concise Answer:** Without errors, sliding-window utilization is $\min(1, \frac{W \cdot d_{\text{trans}}}{d_{\text{trans}} + \text{RTT}})$. With frame error probability $p$, each loss in Go-Back-N wastes roughly $W$ frames (or $\frac{W}{1-p}$), reducing effective throughput significantly compared to Selective Repeat, which only resends the single lost frame ($\text{Efficiency} \propto 1 - p$ when $W$ fills the pipe).
- **Go Deeper:** On high-BDP lossy links (like satellite or transoceanic paths), Selective Repeat / TCP SACK is mandatory because GBN's $W$-frame retransmission penalty destroys throughput.
- **Likely Follow-Up:** What is the optimal window size $W$ to achieve 100% link utilization without loss? ($W \ge 1 + 2a$, where $a = d_{\text{prop}}/d_{\text{trans}}$.)
- **Common Trap:** Using $W$ smaller than $1 + 2a$ and wondering why throughput stays below link rate.
</details>

---

### Topic 3: Network Layer — IPv4, Subnetting, Routing, IPv6 & NAT (Q36–Q60)

<details>
<summary>36. [Basic] What is CIDR, and how did it replace classful IPv4 addressing?</summary>

- **Concise Answer:** Classful addressing wasted huge IP blocks with rigid Class A (`/8`), B (`/16`), and C (`/24`) boundaries. **CIDR (Classless Inter-Domain Routing)** uses variable-length `/prefix` masks (e.g., `192.168.10.0/26`) so networks are sized accurately and multiple contiguous prefixes can be aggregated (**supernetting**) to shrink global BGP routing tables.
- **Go Deeper:** CIDR relies on **Longest Prefix Match (LPM)** in routers so specific routes override aggregated summary routes.
- **Likely Follow-Up:** What is the subnet mask for `/22`? (`255.255.252.0`, covering 4 `/24` blocks = 1,024 IPs.)
- **Common Trap:** Still referring to `10.x.x.x` as "Class A" when discussing modern subnetting—in CIDR, `10.1.2.0/24` is a `/24`, not a `/8`.
</details>

<details>
<summary>37. [Basic] Given `172.16.45.130/26`, find the network address, broadcast address, and usable host range.</summary>

- **Concise Answer:** A `/26` mask is `255.255.255.192` with block size $256 - 192 = 64$ in the 4th octet (`0, 64, 128, 192`). `130` falls in the `128` block. So: Network = `172.16.45.128`, Broadcast = `172.16.45.191`, Usable Range = `172.16.45.129` – `172.16.45.190` (62 hosts).
- **Go Deeper:** Notice `.192` is the *next* subnet's network address, so `192 - 1 = 191` is this subnet's broadcast.
- **Likely Follow-Up:** What if this were an AWS VPC subnet? (Usable IPs drop from 62 to 59 because `.129`, `.130`, `.131` are reserved.)
- **Common Trap:** Mixing up `172.16.45.128` as a usable host IP instead of the network address.
</details>

<details>
<summary>38. [Basic] Why is NAT (Network Address Translation) NOT a security feature?</summary>

- **Concise Answer:** NAT translates private IPs to public IPs to conserve IPv4 addresses—it does not inspect payloads, authenticate users, encrypt traffic, or stop malicious outbound/inbound application exploits. The inbound blocking people attribute to home routers comes from the **stateful firewall** co-located with NAT, not from address translation itself.
- **Go Deeper:** IPv6 removes the need for NAT, yet IPv6 networks are *still* protected by stateful firewalls (dropping unsolicited inbound connections by default).
- **Likely Follow-Up:** Name three protocols or behaviors that NAT breaks. (Peer-to-peer/VoIP SIP embedding IPs in payloads, IPsec AH, and inbound hosting without port forwarding.)
- **Common Trap:** Claiming "putting a server behind NAT makes it secure without a firewall."
</details>

<details>
<summary>39. [Basic] Compare Static NAT, Dynamic NAT, and PAT (NAPT / Overloading).</summary>

- **Concise Answer:** Static NAT maps 1 private IP to 1 fixed public IP (used for hosting servers or cloud IGWs). Dynamic NAT maps private IPs to a pool of public IPs on a first-come basis. **PAT (Port Address Translation)** maps thousands of private IPs to a *single* public IP by rewriting both IP and L4 source port numbers.
- **Go Deeper:** PAT tracks `(Internal IP, Internal Port, External Port, Dst IP, Dst Port, Protocol)` in a translation table; max concurrent connections per public IP/dst tuple is bounded by ~64K ephemeral ports.
- **Likely Follow-Up:** What happens if a NAT gateway runs out of ephemeral ports? (**SNAT port exhaustion**—new outbound connections drop; fixed by adding more public IPs or NAT gateways.)
- **Common Trap:** Calling PAT "NAT" without noting port rewriting, which is the whole reason 1 public IP serves an entire office.
</details>

<details>
<summary>40. [Basic] How does DHCP work (DORA), and what happens when a lease reaches 50% (T1)?</summary>

- **Concise Answer:** A client broadcasts `DHCPDISCOVER` (UDP 68->67), servers reply with `DHCPOFFER`, client broadcasts `DHCPREQUEST` to accept one offer, and the server confirms with `DHCPACK` (providing IP, mask, gateway, DNS, lease time). At **50% (T1)** of the lease, the client sends a *unicast* `DHCPREQUEST` to renew; if unreachable at **87.5% (T2)**, it broadcasts to any DHCP server.
- **Go Deeper:** If DHCP fails completely on Windows/macOS, the OS self-assigns an APIPA link-local IP from `169.254.0.0/16`.
- **Likely Follow-Up:** Why does the client broadcast `DHCPREQUEST` even after receiving a `DHCPOFFER`? (So other DHCP servers that also sent offers know their offers were declined and can reclaim those IPs.)
- **Common Trap:** Thinking DHCP renewal at T1 is a broadcast; T1 is unicast directly to the leasing server.
</details>

<details>
<summary>41. [Intermediate] Explain IPv4 fragmentation: `Identification`, `DF`, `MF`, and `Fragment Offset`.</summary>

- **Concise Answer:** When an IPv4 packet exceeds an outgoing link's MTU and `DF=0`, the router splits the payload into 8-byte-aligned chunks. All fragments share the same `Identification` number; non-final fragments set `MF=1` (More Fragments), the last sets `MF=0`, and `Fragment Offset` stores the byte offset divided by 8. The destination reassembles them.
- **Go Deeper:** If *any* single fragment is lost, the entire IP packet is discarded and TCP must retransmit the whole segment—which is why modern stacks use PMTUD (`DF=1`) to avoid fragmentation.
- **Likely Follow-Up:** Why is `Fragment Offset` measured in 8-byte units? (To represent up to 65,535-byte packets inside a 13-bit field: $8191 \times 8 = 65,528$.)
- **Common Trap:** Making non-final fragment payloads non-multiples of 8 bytes (e.g., 1,380 instead of 1,376).
</details>

<details>
<summary>42. [Intermediate] How does IPv6 improve on IPv4 beyond a 128-bit address space?</summary>

- **Concise Answer:** IPv6 uses a **fixed 40-byte header** (removing options into chained extension headers), drops the **IPv4 header checksum** (L2/L4 already verify integrity, speeding up router forwarding), eliminates **in-flight router fragmentation** (source-only via PMTUD), replaces broadcast with multicast/anycast, and enables **SLAAC** (stateless autoconfiguration) + native **NDP**.
- **Go Deeper:** IPv6's huge `/64` standard LAN subnet breaks host-scanning brute-force worms that easily sweep IPv4 `/24`s.
- **Likely Follow-Up:** What is Dual-Stack vs. Tunneling vs. NAT64? (Dual-Stack runs IPv4+IPv6 natively; Tunneling wraps v6 inside v4; NAT64 translates v6-only clients to v4-only servers.)
- **Common Trap:** Thinking IPv6 has a broadcast address; IPv6 uses multicast (`ff02::1` all-nodes) instead of broadcast.
</details>

<details>
<summary>43. [Intermediate] Compare Distance-Vector (RIP) vs. Link-State (OSPF) routing protocols.</summary>

- **Concise Answer:** Distance-Vector (RIP) shares its full routing table only with direct neighbors ("routing by rumor"), using hop count (max 15) and suffering slow convergence / count-to-infinity loops. Link-State (OSPF) floods Link-State Advertisements (LSAs) so every router builds an identical topology graph and runs **Dijkstra's SPF algorithm** independently for fast, loop-free convergence.
- **Go Deeper:** OSPF scales large enterprises by splitting networks into **Areas** connected to backbone **Area 0**.
- **Likely Follow-Up:** How does RIP mitigate count-to-infinity? (Split Horizon, Route Poisoning with Poison Reverse, and Hold-Down timers—plus max hop 16 = infinity.)
- **Common Trap:** Saying OSPF picks paths by hop count; OSPF uses cumulative **link cost** (inversely proportional to bandwidth).
</details>

<details>
<summary>44. [Intermediate] How does BGP-4 (RFC 4271) work, and what is the difference between eBGP and iBGP?</summary>

- **Concise Answer:** BGP-4 is the Internet's **path-vector** Exterior Gateway Protocol (over TCP 179), exchanging IP prefix reachability tagged with an **AS_PATH** (list of Autonomous Systems traversed) to prevent loops naturally. **eBGP** peers between *different* ASes (advertising routes with AS prepended); **iBGP** distributes external routes *within* the same AS (requiring full mesh or Route Reflectors because iBGP won't re-advertise iBGP routes).
- **Go Deeper:** BGP best-path selection prefers: Highest Local Preference -> Shortest AS_PATH -> Lowest Origin -> Lowest MED -> eBGP over iBGP -> Lowest IGP metric to next hop.
- **Likely Follow-Up:** Does BGP always pick the physically fastest or shortest-latency path? (No—it picks based on policy/Local Pref and AS_PATH hop count!)
- **Common Trap:** Thinking BGP uses UDP or selects routes purely by bandwidth.
</details>

<details>
<summary>45. [Intermediate] What is IP Multicast, IGMP, and PIM?</summary>

- **Concise Answer:** IP Multicast (`224.0.0.0/4`) sends one stream to multiple interested receivers simultaneously without duplicating packets at the source. **IGMP** (Internet Group Management Protocol) lets hosts tell their local router which multicast group they want to join/leave, while **PIM** (Protocol Independent Multicast) builds distribution trees across routers.
- **Go Deeper:** Switches use **IGMP Snooping** to avoid flooding multicast traffic to ports that didn't join the group.
- **Likely Follow-Up:** Why isn't IP multicast widely enabled on the public Internet? (ISP peering complexity, billing, and DoS amplification concerns—CDNs/unicast HLS/DASH dominate instead.)
- **Common Trap:** Confusing multicast (one-to-many subscribed group) with broadcast (all hosts in subnet).
</details>

<details>
<summary>46. [Intermediate] What is Longest Prefix Match (LPM), and trace an example?</summary>

- **Concise Answer:** When multiple routing table entries match a destination IP, the router selects the entry with the **most specific (longest) subnet mask**. For destination `10.1.5.20` matching `0.0.0.0/0`, `10.1.0.0/16`, and `10.1.5.0/24`, the router chooses `10.1.5.0/24` regardless of route metrics.
- **Go Deeper:** Hardware routers store prefixes in **TCAM** for single-cycle parallel lookup.
- **Likely Follow-Up:** When does Administrative Distance (AD) matter instead of LPM? (Only when two different routing protocols advertise the *exact same* prefix and mask.)
- **Common Trap:** Picking `10.1.0.0/16` because it has a lower OSPF metric than a `/24` static route.
</details>

<details>
<summary>47. [Intermediate] What is Anycast, and how do DNS root servers and CDNs use it?</summary>

- **Concise Answer:** Anycast assigns the *exact same IP prefix* to multiple geographically distributed servers, which all advertise it via BGP. Internet routers naturally forward each user's packets to the topologically nearest PoP, providing automatic geographic load balancing and DDoS absorption.
- **Go Deeper:** If one Anycast PoP goes down and withdraws its BGP route, traffic automatically shifts to the next-nearest PoP within seconds.
- **Likely Follow-Up:** Does Anycast work well for long-lived stateful TCP connections? (Yes as long as BGP routes stay stable, though major route flaps can break active TCP flows if packets shift PoPs mid-stream.)
- **Common Trap:** Confusing Anycast (1-to-nearest) with Multicast (1-to-many).
</details>

<details>
<summary>48. [Advanced] What is BGP hijacking, and how does RPKI prevent it?</summary>

- **Concise Answer:** Because BGP historically trusted peer announcements, a misconfigured or malicious AS can advertise a more specific prefix (e.g., `/24`) belonging to someone else, hijacking global traffic. **RPKI (Resource Public Key Infrastructure)** lets prefix owners publish cryptographically signed **ROAs (Route Origin Authorizations)** mapping prefixes to authorized origin ASNs, allowing routers to drop `Invalid` announcements.
- **Go Deeper:** Route Origin Validation (ROV) stops *origin* spoofing; ASPA (AS Provider Authorization) is emerging to also validate the *AS_PATH* against route leaks.
- **Likely Follow-Up:** Why can't you hijack a `/24` by advertising a `/25` on the public Internet? (Actually, `/25`+ prefixes are usually filtered by ISPs—`/24` is the longest IPv4 prefix generally accepted in the global DFZ!)
- **Common Trap:** Thinking TLS stops BGP hijacking; TLS protects data confidentiality/authenticity, not route availability (and attackers can still blackhole traffic or trick non-DV checks).
</details>

<details>
<summary>49. [Advanced] Explain CGNAT (Carrier-Grade NAT) and its impact on users and applications.</summary>

- **Concise Answer:** ISPs short on public IPv4 addresses deploy CGNAT (`100.64.0.0/10` per RFC 6598) to put thousands of home routers behind a second layer of ISP NAT ("double NAT"). This breaks inbound port forwarding, complicates P2P/gaming NAT traversal (requiring STUN/TURN), and forces ISPs to log port-allocation timestamps for legal traceability.
- **Go Deeper:** Because multiple subscribers share one public IP, IP-based rate limiting or abuse bans can accidentally affect innocent neighbors.
- **Likely Follow-Up:** Why did IANA reserve `100.64.0.0/10` specifically for CGNAT instead of using `10.0.0.0/8`? (To prevent IP collisions with customers' own internal `10.x` or `192.168.x` LANs!)
- **Common Trap:** Assuming a home router's WAN IP is always a globally routable public IPv4 address.
</details>

<details>
<summary>50. [Advanced] How does SLAAC (Stateless Address Autoconfiguration) work in IPv6?</summary>

- **Concise Answer:** In SLAAC, a host generates its own 64-bit Interface ID (using random privacy extensions RFC 8981 or EUI-64), listens for a router's ICMPv6 **Router Advertisement (RA)** containing the `/64` network prefix, combines them into a 128-bit IPv6 address, and runs **DAD (Duplicate Address Detection)** via Neighbor Solicitation before using it—no DHCPv6 server required.
- **Go Deeper:** Networks often pair SLAAC with **RDNSS** (DNS info inside RAs) or **Stateless DHCPv6** (for DNS/NTP options only).
- **Likely Follow-Up:** Why is EUI-64 (deriving Interface ID from MAC) avoided on client devices today? (It embeds your permanent MAC address in every outbound IPv6 packet, enabling cross-network tracking.)
- **Common Trap:** Thinking IPv6 requires DHCPv6 to get an IP address.
</details>

<details>
<summary>51. [Basic] What is the difference between a `/30` and a `/31` subnet on point-to-point router links?</summary>

- **Concise Answer:** A `/30` has 4 IPs (network, 2 usable, broadcast), wasting 50% of addresses on a 2-router link. **RFC 3021** allows `/31` on point-to-point links (2 total IPs, both usable, no network/broadcast needed), cutting IPv4 consumption in half.
- **Go Deeper:** All modern enterprise routers (Cisco, Juniper, Linux) support `/31` natively on P2P interfaces.
- **Likely Follow-Up:** Can you use `/31` on a multi-access Ethernet LAN with 2 PCs? (No, Ethernet LANs need network/broadcast addresses; use `/30` or larger.)
- **Common Trap:** Answering "0 usable hosts" for `/31` without mentioning RFC 3021.
</details>

<details>
<summary>52. [Intermediate] What is ICMP, and name 4 critical ICMP message types?</summary>

- **Concise Answer:** ICMP (Internet Control Message Protocol, IP Protocol 1) carries network diagnostics and error reports rather than user data. Four key types: **Echo Request/Reply** (Types 8/0, used by `ping`), **Destination Unreachable** (Type 3, including Code 4 `Fragmentation Needed`), **Time Exceeded** (Type 11, used by `traceroute`), and **Redirect** (Type 5).
- **Go Deeper:** ICMP Redirects are typically disabled in secure networks to prevent attackers from injecting malicious host routes.
- **Likely Follow-Up:** Why shouldn't firewalls blindly block *all* ICMP? (Blocking Type 3 Code 4 breaks Path MTU Discovery and causes TCP stalls.)
- **Common Trap:** Thinking ICMP runs over UDP or TCP; it sits directly inside IP.
</details>

<details>
<summary>53. [Intermediate] Explain VLSM (Variable Length Subnet Masking) and design a quick allocation.</summary>

- **Concise Answer:** VLSM allows subdividing a network into subnets of *different* sizes (e.g., `/24`, `/26`, `/30`) to match each segment's host count instead of wasting a fixed mask everywhere. Always allocate from **largest subnet to smallest** to keep CIDR block boundaries aligned and avoid fragmentation.
- **Go Deeper:** Example: from `192.168.1.0/24`, give 100 hosts `192.168.1.0/25` (126 usable), 25 hosts `192.168.1.128/27` (30 usable), and a P2P link `192.168.1.160/30` (2 usable).
- **Likely Follow-Up:** What happens if you allocate the `/30` at `.0` first? (You can't place the `/25` at `.0` anymore; you'd have to jump to `.128`, stranding 124 IPs.)
- **Common Trap:** Overlapping subnet ranges when manually calculating VLSM.
</details>

<details>
<summary>54. [Advanced] What is ECMP (Equal-Cost Multi-Path) routing, and how does it avoid out-of-order TCP packets?</summary>

- **Concise Answer:** ECMP allows a router to install multiple next-hops with identical routing metrics for the same destination prefix, spreading traffic across all links. Instead of per-packet round-robin (which reorders TCP segments and triggers false duplicate ACKs), routers hash the **5-tuple** `(Src IP, Dst IP, Protocol, Src Port, Dst Port)` so each TCP flow stays pinned to one path.
- **Go Deeper:** Consistent hashing (resilient ECMP) minimizes flow reshuffling when one ECMP link fails or recovers.
- **Likely Follow-Up:** What happens if an elephant flow (one huge TCP connection) shares an ECMP fabric with mice flows? (The elephant flow is pinned to a single link, potentially causing hash polarization/congestion on one path.)
- **Common Trap:** Assuming ECMP load-balances a single TCP flow across multiple paths packet-by-packet.
</details>

<details>
<summary>55. [Advanced] What is Reverse Path Filtering (uRPF), and when can it break legitimate traffic?</summary>

- **Concise Answer:** uRPF (Unicast Reverse Path Forwarding) is an anti-spoofing check where a router verifies that a packet's *Source IP* would be routed back out the same interface on which the packet arrived. In **strict mode**, it breaks **asymmetric routing** (e.g., dual-ISP setups where outbound goes ISP 1 and return arrives via ISP 2) by dropping valid return packets.
- **Go Deeper:** **Loose mode** uRPF only checks that *some* route exists to the source IP in the FIB, allowing asymmetric paths while still blocking bogons.
- **Likely Follow-Up:** Where in Linux is uRPF configured? (`sysctl net.ipv4.conf.<iface>.rp_filter` — `1` = strict, `2` = loose, `0` = off.)
- **Common Trap:** Enabling strict `rp_filter=1` on multi-homed Linux routers or VPN gateways with asymmetric paths.
</details>


---

### Topic 4: Transport Layer — TCP, UDP & QUIC (Q56–Q85)

<details>
<summary>56. [Basic] What is a socket, and what 5-tuple uniquely identifies a TCP connection?</summary>

- **Concise Answer:** A socket is a kernel endpoint for communication (`IP + Port`). An active TCP connection is uniquely identified by the **5-tuple**: `(Protocol, Source IP, Source Port, Destination IP, Destination Port)`. This is why a web server listening on a single port (`443`) can serve millions of concurrent clients.
- **Go Deeper:** Because `Destination IP:Port` (`server:443`) and `Protocol` (`TCP`) are fixed, a single client IP can open up to ~65,535 concurrent connections to the same server IP:port using distinct ephemeral source ports.
- **Likely Follow-Up:** Does a listening socket on `0.0.0.0:443` use 1 file descriptor or 1 per client? (1 fd for `LISTEN`, plus 1 new fd returned by `accept()` per established client connection.)
- **Common Trap:** Thinking a server needs a separate port number for every connected client.
</details>

<details>
<summary>57. [Basic] Walk through the TCP 3-way handshake and explain why it's 3 steps instead of 2.</summary>

- **Concise Answer:** Client sends `SYN (seq=x)`; Server replies `SYN-ACK (seq=y, ack=x+1)`; Client replies `ACK (seq=x+1, ack=y+1)`. Three steps are required so *both* sides synchronize their initial sequence numbers (ISNs) and verify bidirectional reachability before exchanging data.
- **Go Deeper:** In a 2-way handshake, a delayed duplicate `SYN` from an old connection could trick the server into allocating state and accepting stale data without client confirmation.
- **Likely Follow-Up:** Why are Initial Sequence Numbers (ISNs) randomized instead of starting at 0? (To prevent off-path TCP sequence-prediction spoofing attacks and collisions with old delayed segments.)
- **Common Trap:** Saying `SYN` doesn't consume a sequence number; both `SYN` and `FIN` consume 1 sequence number (`ack = x + 1`).
</details>

<details>
<summary>58. [Basic] Walk through the TCP 4-way teardown (`FIN`) and explain half-close.</summary>

- **Concise Answer:** Because TCP is full-duplex, each direction closes independently. Active closer sends `FIN` -> passive closer replies `ACK` (entering `CLOSE_WAIT`, half-closed: passive side can still send data!) -> passive closer sends its own `FIN` -> active closer replies `ACK` and enters `TIME_WAIT`.
- **Go Deeper:** Often the server has no more data to send and piggybacks `FIN` + `ACK` together, making it look like 3 packets on the wire.
- **Likely Follow-Up:** When is `RST` sent instead of `FIN`? (For abrupt aborts: closed port, crashed process, or `SO_LINGER` timeout=0.)
- **Common Trap:** Confusing `FIN` (graceful per-direction close) with `RST` (immediate connection abort).
</details>

<details>
<summary>59. [Basic] Compare TCP vs. UDP and name 4 real-world protocols for each.</summary>

- **Concise Answer:** **TCP (RFC 9293)** is connection-oriented, reliable, ordered byte-stream delivery with flow and congestion control (20 B min header). **UDP** is connectionless, unreliable message-oriented datagram delivery with minimal 8-byte header and zero handshake or head-of-line blocking. TCP: HTTP/1.1-2, SSH, SMTP, PostgreSQL. UDP: DNS, DHCP, VoIP/WebRTC, QUIC (HTTP/3).
- **Go Deeper:** Applications using UDP (like QUIC, CoAP, or game engines) often implement custom selective reliability in user space without TCP's stream-wide blocking.
- **Likely Follow-Up:** Does UDP guarantee packet order? (No—packets can arrive out of order or be duplicated.)
- **Common Trap:** Saying "UDP has no checksum"; UDP has a 16-bit checksum (mandatory in IPv6, optional in IPv4 though enabled by default).
</details>

<details>
<summary>60. [Basic] What is the difference between Flow Control and Congestion Control in TCP?</summary>

- **Concise Answer:** **Flow control** prevents a fast sender from overflowing a slow *receiver's* socket buffer using the receiver-advertised window (`rwnd`). **Congestion control** prevents the sender from overloading *intermediate network routers/links* using a sender-computed congestion window (`cwnd`). Effective send window = $\min(\text{cwnd}, \text{rwnd})$.
- **Go Deeper:** `rwnd` is explicitly carried in every TCP header's 16-bit Window field (scaled by Window Scale); `cwnd` is never sent on the wire—the sender infers it from ACKs, drops, or RTT.
- **Likely Follow-Up:** What happens if `rwnd = 0`? (Sender pauses data and sends periodic **Zero Window Probes** to detect when buffer space reopens.)
- **Common Trap:** Confusing `rwnd` (receiver buffer) with `cwnd` (network capacity).
</details>

<details>
<summary>61. [Intermediate] Why does `TIME_WAIT` exist, and why does it last $2 \times \text{MSL}$?</summary>

- **Concise Answer:** The active closer stays in `TIME_WAIT` for $2 \times \text{MSL}$ (Maximum Segment Lifetime, typically 60–120 seconds) for two reasons: (1) to ensure any delayed duplicate packets from the old connection expire in the network before the 5-tuple is reused, and (2) to retransmit the final `ACK` if it was lost so the passive closer doesn't get stuck in `LAST_ACK`.
- **Go Deeper:** Only the **active closer** (whichever side sent `FIN` first) enters `TIME_WAIT`—which is why servers should usually let clients close connections, or use connection pooling.
- **Likely Follow-Up:** How do high-traffic proxies avoid `TIME_WAIT` port exhaustion? (Use HTTP keep-alive/connection pooling, multiple backend IPs/ports, or `SO_REUSEADDR` / `tcp_tw_reuse` with TCP timestamps.)
- **Common Trap:** Recommending disabling `TIME_WAIT` (`SO_LINGER` RST) blindly, which risks silent data corruption from delayed packets.
</details>

<details>
<summary>62. [Intermediate] Explain TCP Slow Start, Congestion Avoidance, Fast Retransmit, and Fast Recovery (AIMD).</summary>

- **Concise Answer:** In **Slow Start**, `cwnd` starts at `initcwnd` (e.g., 10 MSS) and **doubles every RTT** (+1 MSS per ACK) until reaching `ssthresh`. In **Congestion Avoidance**, `cwnd` grows linearly (+1 MSS per RTT). On **3 duplicate ACKs** (packet loss, pipe still flowing), **Fast Retransmit** resends the missing segment immediately and **Fast Recovery** halves `cwnd` (AIMD) rather than dropping to 1 MSS; on an **RTO timeout**, `cwnd` resets to 1 MSS.
- **Go Deeper:** Classic **Reno/CUBIC** treat packet loss as congestion; **TCP BBR** models bottleneck bandwidth and minimum RTT instead, performing much better on high-BDP or slightly lossy links.
- **Likely Follow-Up:** Why does "Slow Start" grow *exponentially*? ("Slow" compared to blasting at full line rate immediately, starting from a small `initcwnd` and doubling each RTT.)
- **Common Trap:** Thinking TCP always drops `cwnd` to 1 MSS on any packet loss; 3 duplicate ACKs only halve `cwnd`.
</details>

<details>
<summary>63. [Intermediate] What is TCP Head-of-Line (HoL) blocking, and how does HTTP/2 suffer from it?</summary>

- **Concise Answer:** TCP delivers a single ordered byte stream to the application. If *one* TCP packet is lost, the receiver's kernel buffers all subsequent packets—even if they belong to completely independent HTTP/2 streams—until the lost packet is retransmitted and arrives. Thus, 1% packet loss stalls *all* multiplexed HTTP/2 streams on that connection.
- **Go Deeper:** HTTP/2 solved *application-layer* HoL blocking from HTTP/1.1, but exposed *transport-layer* HoL blocking in TCP.
- **Likely Follow-Up:** How does HTTP/3 (QUIC) fix this? (QUIC multiplexes independent streams over UDP, so a lost packet only stalls the specific stream whose frame was in that packet.)
- **Common Trap:** Saying HTTP/2 has no head-of-line blocking at all.
</details>

<details>
<summary>64. [Intermediate] Explain Nagle's Algorithm vs. Delayed ACKs and why combining them causes 40–200 ms stalls.</summary>

- **Concise Answer:** **Nagle's Algorithm** buffers small writes until either a full MSS is accumulated or the previous segment is ACKed (reducing tiny-packet overhead). **Delayed ACKs** wait up to ~40–200 ms to piggyback an ACK onto return data. Together, a sender doing two small `write()`s waits for the first ACK (Nagle), while the receiver waits to send an ACK (Delayed ACK)—creating an artificial 40–200 ms stall per request!
- **Go Deeper:** Disable Nagle with `TCP_NODELAY` for latency-sensitive protocols (HTTP, SSH, Redis, PostgreSQL, gaming) and use `writev()`/user-space buffering instead.
- **Likely Follow-Up:** When is Nagle useful? (Unbuffered interactive typing over high-latency links where each keystroke would otherwise send a 41-byte packet.)
- **Common Trap:** Leaving `TCP_NODELAY` off on RPC/REST servers and blaming the network for 40 ms API pauses.
</details>

<details>
<summary>65. [Intermediate] What are TCP SACK (Selective Acknowledgement) and Window Scaling?</summary>

- **Concise Answer:** **Window Scaling (RFC 7323)** multiplies TCP's 16-bit Window field (max 64 KB) by $2^{\text{shift}}$ (up to 1 GB), essential for filling high-BDP links. **SACK (RFC 2018)** lets the receiver report non-contiguous blocks of received bytes in TCP options so the sender retransmits *only* the missing segments instead of everything after the gap.
- **Go Deeper:** Both options must be negotiated in the initial `SYN` / `SYN-ACK` packets; they cannot be turned on mid-connection.
- **Likely Follow-Up:** What happens if a middlebox strips the Window Scale option? (Throughput caps at $64\text{ KB} / \text{RTT}$, e.g., ~5.2 Mbps at 100 ms RTT.)
- **Common Trap:** Thinking TCP's 16-bit header field limits modern TCP buffers to 64 KB.
</details>

<details>
<summary>66. [Intermediate] How does QUIC (RFC 9000) work over UDP, and what are its main advantages?</summary>

- **Concise Answer:** QUIC is a secure, multiplexed transport protocol built on UDP (typically port 443) that integrates **TLS 1.3** directly into its handshake, completing transport + encryption setup in **1 RTT** (0-RTT on resume). It provides independent streams (no cross-stream HoL blocking), encrypts transport headers (preventing middlebox ossification), and supports **Connection Migration** via Connection IDs.
- **Go Deeper:** Connection Migration lets a smartphone switch from Wi-Fi to 5G (changing its IP) while keeping active downloads/calls alive because QUIC identifies sessions by a 64-bit Connection ID rather than the 4-tuple.
- **Likely Follow-Up:** Why did QUIC build on UDP instead of creating a new IP protocol number? (Middleboxes, NATs, and enterprise firewalls drop unknown IP protocols; UDP 443 traverses existing networks.)
- **Common Trap:** Thinking QUIC is "unreliable" because it runs over UDP; QUIC implements full reliability, SACK, and congestion control per stream.
</details>

<details>
<summary>67. [Intermediate] What is a `SYN` flood, and how do SYN Cookies defend against it?</summary>

- **Concise Answer:** In a `SYN` flood, an attacker sends thousands of `SYN` packets with spoofed source IPs, filling the server's **SYN queue** with half-open `SYN_RECEIVED` entries so legitimate clients are dropped. **SYN Cookies** avoid allocating any server memory on `SYN`—instead, the server encodes connection parameters into a cryptographic `SYN-ACK` sequence number (`ISN`) and only allocates socket state if the client returns a valid `ACK`.
- **Go Deeper:** SYN Cookies have a trade-off: they limit TCP options (like Window Scale or SACK) unless encoded in timestamps, so Linux only activates them automatically when the SYN queue overflows.
- **Likely Follow-Up:** What is the difference between the SYN queue (`tcp_max_syn_backlog`) and the Accept queue (`somaxconn`)? (SYN queue holds half-open `SYN_RECEIVED` sockets; Accept queue holds completed `ESTABLISHED` sockets waiting for `accept()`.)
- **Common Trap:** Thinking SYN Cookies protect against volumetric bandwidth saturation; they only protect server *memory/queue* exhaustion.
</details>

<details>
<summary>68. [Intermediate] What is TCP Keepalive vs. HTTP Keep-Alive?</summary>

- **Concise Answer:** **HTTP Keep-Alive** (persistent connections) reuses an existing TCP connection for multiple sequential HTTP requests/responses to avoid repeated handshakes. **TCP Keepalive** is a kernel-level probe sent on an *idle* TCP socket (defaulting to ~2 hours on Linux) to detect dead peers or keep stateful NAT/firewall mappings alive.
- **Go Deeper:** Application protocols like gRPC/WebSockets/MQTT use their own fast application-layer heartbeats (`PING`/`PONG` every 15–60s) rather than relying on TCP's 2-hour default keepalive.
- **Likely Follow-Up:** Why do cloud NAT Gateways / ALBs drop idle TCP connections after 60–350 seconds? (To reclaim finite NAT/state-table memory for dead clients.)
- **Common Trap:** Confusing HTTP persistent connections with TCP keepalive probes.
</details>

<details>
<summary>69. [Advanced] Compare TCP CUBIC vs. TCP BBR congestion control.</summary>

- **Concise Answer:** **CUBIC** (longtime Linux default) is **loss-based**: it grows `cwnd` using a cubic function and backs off only when a packet drops—meaning it deliberately fills router buffers until overflow (**bufferbloat**) and collapses on random wireless loss. **BBR** (Bottleneck Bandwidth and RTT) is **model-based**: it periodically probes max bandwidth and min RTT to pace packets right at the BDP, keeping queues near empty and maintaining high throughput even under small packet loss.
- **Go Deeper:** BBRv1 could be overly aggressive when competing against CUBIC flows in shallow buffers; BBRv2/v3 improves fairness and ECN responsiveness.
- **Likely Follow-Up:** When does BBR show the biggest win over CUBIC? (High-BDP paths with moderate loss, like international mobile/Wi-Fi streaming.)
- **Common Trap:** Assuming BBR is "faster" because it ignores congestion; it actually avoids *creating* buffer congestion.
</details>

<details>
<summary>70. [Advanced] What is TCP Fast Open (TFO), and why is it rarely used on the open web today?</summary>

- **Concise Answer:** TFO (RFC 7413) lets a returning client send HTTP data *inside* the initial `SYN` packet using a cryptographic TFO cookie from a previous visit, saving 1 RTT on TCP setup. It is rarely enabled on the public web because middleboxes/firewalls often drop `SYN` packets carrying data, and QUIC/HTTP/3 achieves 0-RTT/1-RTT cleanly over UDP without middlebox interference.
- **Go Deeper:** TFO also requires idempotent requests because replayed `SYN`s could duplicate data.
- **Likely Follow-Up:** Which protocol replaced TFO's goal in practice? (QUIC / HTTP/3.)
- **Common Trap:** Claiming standard TCP sends HTTP `GET` inside the `SYN` packet.
</details>

<details>
<summary>71. [Advanced] Explain ECN (Explicit Congestion Notification) and how it works across L3 and L4.</summary>

- **Concise Answer:** Instead of dropping packets when queues grow, ECN-capable routers mark two IP header bits (`CE` — Congestion Experienced). The receiver echoes this back in the TCP header (`ECE` flag), and the sender reduces `cwnd` and sets `CWR` (Congestion Window Reduced)—signaling congestion with **zero packet loss** and zero retransmission delay.
- **Go Deeper:** ECN is heavily used inside modern data centers (e.g., DCTCP / RoCEv2) where microsecond tail latency matters.
- **Likely Follow-Up:** Why must both endpoints negotiate ECN in `SYN`/`SYN-ACK`? (If the receiver doesn't echo `ECE`, the sender wouldn't know the router marked `CE`.)
- **Common Trap:** Thinking routers modify TCP flags directly; routers only mark IP `CE` bits, and endpoints handle TCP `ECE`/`CWR`.
</details>

<details>
<summary>72. [Basic] What is the purpose of Ephemeral Ports?</summary>

- **Concise Answer:** Ephemeral ports (IANA `49152–65535`; Linux default `32768–60999`) are short-lived client-side source ports automatically assigned by the OS kernel when a client calls `connect()`, allowing multiple client processes/tabs to talk to the same server IP and port (`443`) simultaneously.
- **Go Deeper:** A proxy connecting to *one* backend `IP:port` can hit **ephemeral port exhaustion** (~28K–64K connections) unless it uses multiple local source IPs or backend ports.
- **Likely Follow-Up:** How can you check the ephemeral port range on Linux? (`cat /proc/sys/net/ipv4/ip_local_port_range`.)
- **Common Trap:** Thinking port `443` on a server is limited to 65,535 total clients; the limit is per `(Client IP, Server IP, Server Port)` tuple.
</details>

<details>
<summary>73. [Intermediate] What is TCP Silly Window Syndrome (SWS), and how is it prevented?</summary>

- **Concise Answer:** SWS occurs when a sender transmits tiny 1-byte segments or a receiver advertises tiny 1-byte windows repeatedly, wasting 40+ bytes of IP/TCP headers per byte of data. It is prevented by **Clark's solution** on the receiver (don't advertise window updates until at least 1 MSS or half the buffer is free) and **Nagle's algorithm** on the sender.
- **Go Deeper:** Both sides independently prevent SWS from starving network efficiency.
- **Likely Follow-Up:** How does SWS differ from normal small-packet latency? (SWS is specifically pathological 1-byte window churn under full-buffer conditions.)
- **Common Trap:** Confusing SWS with `TIME_WAIT` exhaustion.
</details>

<details>
<summary>74. [Intermediate] How does `SO_REUSEADDR` differ from `SO_REUSEPORT` on Linux?</summary>

- **Concise Answer:** `SO_REUSEADDR` allows a server to `bind()` to a port even if old connections from a previous restart are still in `TIME_WAIT` (avoiding `EADDRINUSE` on restart). `SO_REUSEPORT` allows *multiple* worker processes/threads to bind to the exact same `IP:port` simultaneously, with the kernel hashing incoming connections across them for multi-core scaling.
- **Go Deeper:** High-performance servers like Nginx and Envoy use `SO_REUSEPORT` to eliminate lock contention on a single shared accept queue.
- **Likely Follow-Up:** Can an unrelated user steal your port with `SO_REUSEPORT`? (No—Linux requires all processes binding the same port to have the same effective UID.)
- **Common Trap:** Thinking `SO_REUSEADDR` lets two active servers listen on the same `0.0.0.0:80` simultaneously.
</details>

<details>
<summary>75. [Advanced] Why is TCP sequence number wraparound a risk on 100 Gbps links, and how does PAWS solve it?</summary>

- **Concise Answer:** TCP's 32-bit sequence number wraps around every $2^{32}\text{ bytes} \approx 4.29\text{ GB}$. On a 100 Gbps link ($12.5\text{ GB/s}$), sequence numbers wrap in just **0.34 seconds**—far shorter than the 120s MSL! **PAWS (Protect Against Wrapped Sequences, RFC 7323)** uses TCP Timestamps to distinguish fresh packets from stale delayed duplicates that share the same 32-bit sequence number.
- **Go Deeper:** PAWS is automatically active whenever TCP Timestamps (`TSval`/`TSecr`) are negotiated in `SYN`.
- **Likely Follow-Up:** At what link speed does wraparound happen in under 60 seconds? ($4.29\text{ GB} / 60\text{ s} \approx 572\text{ Mbps}$—meaning even 1 Gbps links wrap in ~34 seconds!)
- **Common Trap:** Assuming 32-bit sequence numbers are plenty because a single packet is only 1,500 bytes.
</details>

---

### Topic 5: Application Layer — HTTP, TLS, DNS, Proxies & APIs (Q76–Q110)

<details>
<summary>76. [Basic] Compare HTTP/1.1, HTTP/2 (RFC 9113), and HTTP/3 (RFC 9114).</summary>

- **Concise Answer:** **HTTP/1.1** uses plain-text headers and suffers application HoL blocking (browsers open 6 parallel TCP connections per origin). **HTTP/2** uses binary framing, **HPACK** header compression, and **multiplexing** over 1 TCP connection (still vulnerable to TCP HoL blocking). **HTTP/3** runs over **QUIC (UDP)** with **QPACK**, eliminating TCP HoL blocking and cutting handshake latency to 1 RTT (0-RTT resume).
- **Go Deeper:** All three share the exact same **HTTP Semantics (RFC 9110)**—methods, status codes, headers, and caching rules.
- **Likely Follow-Up:** Why did HTTP/2 Server Push get deprecated/removed in most browsers? (Complex cache guessing; `103 Early Hints` with `<link rel=preload>` proved simpler and more effective.)
- **Common Trap:** Thinking HTTP/2 uses UDP or changes `GET`/`POST` semantics.
</details>

<details>
<summary>77. [Basic] Explain `PUT` vs. `POST` vs. `PATCH`, and what "idempotent" means.</summary>

- **Concise Answer:** An operation is **idempotent** if repeating it multiple times produces the same server state as executing it once. `PUT` replaces (or upserts) the full resource at a known URI and is **idempotent**. `POST` creates a new resource or triggers a non-idempotent action (repeating creates duplicates). `PATCH` applies a partial update (not inherently idempotent unless designed with absolute values).
- **Go Deeper:** In distributed APIs (like payments), clients attach an `Idempotency-Key` header to `POST` requests so safe retries don't double-charge users.
- **Likely Follow-Up:** Are `GET`, `HEAD`, and `DELETE` idempotent? (Yes—`GET`/`HEAD` are also *safe* [read-only]; `DELETE` is idempotent because deleting an already-deleted resource still leaves it deleted.)
- **Common Trap:** Confusing *safe* (no state change) with *idempotent* (repeated calls = same final state).
</details>

<details>
<summary>78. [Basic] How does HTTP caching work (`Cache-Control`, `ETag`, `304 Not Modified`)?</summary>

- **Concise Answer:** `Cache-Control: max-age=3600` tells browsers/CDNs to serve a cached response locally for 1 hour without contacting the server (**freshness**). Once stale, the client sends a conditional request (`If-None-Match: "<etag>"`); if unchanged, the server replies **`304 Not Modified`** with an empty body, saving bandwidth.
- **Go Deeper:** Use `Cache-Control: public, max-age=31536000, immutable` for content-hashed static bundles (`app.a1b2c3.js`), and `no-cache` (meaning "revalidate every time", NOT "don't store") or `no-store` (never cache sensitive data).
- **Likely Follow-Up:** What is the difference between `no-cache` and `no-store`? (`no-cache` stores the response but must revalidate via `ETag` before reuse; `no-store` forbids writing it to any cache/disk.)
- **Common Trap:** Using `Cache-Control: no-cache` for sensitive banking PII thinking it prevents disk caching (you need `no-store`).
</details>

<details>
<summary>79. [Basic] Walk through the DNS resolution hierarchy (Stub -> Recursive -> Root -> TLD -> Authoritative).</summary>

- **Concise Answer:** When uncached locally, the OS stub resolver queries a **Recursive Resolver** (ISP or `1.1.1.1`). The recursive resolver iteratively queries a **Root** nameserver (`.`), which refers it to the **TLD** nameserver (`.com`), which refers it to the domain's **Authoritative** nameserver (`ns1.example.com`), which returns the final `A`/`AAAA` IP record (cached per `TTL`).
- **Go Deeper:** Client -> Recursive is a **recursive** query (do the full lookup for me); Recursive -> Root/TLD/Auth are **iterative** queries (give me the best referral you have).
- **Likely Follow-Up:** What are the main DNS record types (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `PTR`)? (`A`=IPv4, `AAAA`=IPv6, `CNAME`=alias, `MX`=mail server, `TXT`=SPF/DKIM/verification, `NS`=delegated nameserver, `PTR`=reverse IP-to-name.)
- **Common Trap:** Thinking your laptop queries the Root `.` servers directly.
</details>

<details>
<summary>80. [Basic] What is the difference between a Forward Proxy and a Reverse Proxy?</summary>

- **Concise Answer:** A **Forward Proxy** sits in front of *clients* (outbound), hiding client IPs and enforcing corporate filtering/caching. A **Reverse Proxy** sits in front of *origin servers* (inbound, e.g., Nginx/Envoy/ALB), terminating TLS, load balancing, caching, and hiding backend topology from clients.
- **Go Deeper:** Forward proxies act on behalf of clients; reverse proxies act on behalf of servers.
- **Likely Follow-Up:** How does a forward proxy handle HTTPS (`CONNECT`)? (Client sends `HTTP CONNECT host:443`, proxy opens a raw TCP tunnel to the target, and TLS runs end-to-end unless enterprise SSL inspection is configured.)
- **Common Trap:** Calling Nginx in front of an API a "forward proxy."
</details>

<details>
<summary>81. [Intermediate] Explain the TLS 1.3 (RFC 8446) 1-RTT handshake and how it differs from TLS 1.2.</summary>

- **Concise Answer:** TLS 1.3 eliminates legacy RSA key transport, CBC/RC4/SHA-1, and renegotiation, mandating ephemeral Diffie-Hellman (**Forward Secrecy**). The client sends `ClientHello` with supported ciphers and a speculative `key_share` (e.g., X25519). In **1 RTT**, the server replies with `ServerHello`, encrypted `Certificate`, `CertificateVerify` (signature), and `Finished`; the client verifies the cert, sends `Finished`, and immediately sends HTTP data.
- **Go Deeper:** TLS 1.2 required **2 RTTs** because key exchange happened in a second round trip after cipher negotiation. TLS 1.3 also supports **0-RTT** early data via PSK tickets (with replay caveats).
- **Likely Follow-Up:** What is **Perfect Forward Secrecy (PFS)**? (Using ephemeral per-session ECDHE keys so even if the server's long-term private key is stolen later, past recorded traffic cannot be decrypted.)
- **Common Trap:** Saying TLS 1.3 encrypts data using the server's RSA/ECDSA public key directly; public-key crypto is only used for *authentication* (signatures) and key agreement, while bulk data uses symmetric AEAD (AES-GCM / ChaCha20-Poly1305).
</details>

<details>
<summary>82. [Intermediate] How does a client verify an X.509 TLS certificate chain?</summary>

- **Concise Answer:** The server sends its leaf certificate plus intermediate CA certificate(s). The client verifies: (1) cryptographic signatures up the chain to a **Root CA** pre-installed in the OS/browser trust store, (2) hostname matches the **SAN (Subject Alternative Name)**, (3) current time is within validity dates, (4) `KeyUsage` allows server auth, and (5) revocation status (OCSP stapling / CRLite).
- **Go Deeper:** Modern browsers ignore the legacy `CN` (Common Name) field and strictly require the domain to appear in `SAN`.
- **Likely Follow-Up:** Why do servers use Intermediate CAs instead of signing directly with the Root CA? (So the Root CA private key can stay offline in an air-gapped vault; if an Intermediate is compromised, it can be revoked without invalidating the Root.)
- **Common Trap:** Thinking the server sends the Root CA certificate and the client trusts it blindly; the Root CA *must* already be in the client's local trust store.
</details>

<details>
<summary>83. [Intermediate] Compare DoH (DNS over HTTPS) and DoT (DNS over TLS) vs. DNSSEC.</summary>

- **Concise Answer:** **DoT (port 853)** and **DoH (port 443)** encrypt the *transport* between client and recursive resolver, providing privacy from eavesdroppers and local ISPs. **DNSSEC** cryptographically *signs* DNS records (`RRSIG`/`DNSKEY`) so resolvers verify record authenticity/integrity end-to-end from the authoritative server, without encrypting queries.
- **Go Deeper:** They are complementary: DoH/DoT = privacy in transit; DNSSEC = integrity against cache poisoning.
- **Likely Follow-Up:** Why do some enterprises dislike DoH on port 443? (Browsers using DoH bypass local corporate DNS resolvers, split-horizon internal domains, and DNS-based malware filtering.)
- **Common Trap:** Thinking DNSSEC encrypts DNS queries.
</details>

<details>
<summary>84. [Intermediate] Compare WebSockets, Server-Sent Events (SSE), and Long Polling.</summary>

- **Concise Answer:** **Long Polling** holds an HTTP request open until data is ready, then reconnects (high HTTP header overhead). **SSE (`text/event-stream`)** keeps a single HTTP connection open for **unidirectional server-to-client** streaming with automatic browser reconnection. **WebSockets** upgrade HTTP (`101 Switching Protocols`) to a persistent **full-duplex** TCP frame stream for bidirectional real-time apps.
- **Go Deeper:** SSE works cleanly over HTTP/2 multiplexing (no 6-connection browser limit) and is ideal for LLM token streaming or live feeds; WebSockets shine for chat, multiplayer games, and collaborative editors.
- **Likely Follow-Up:** Can WebSockets cross CORS/proxies easily? (Some legacy proxies strip `Upgrade` headers; SSE is pure HTTP and traverses proxies effortlessly.)
- **Common Trap:** Reaching for WebSockets when you only need server-to-client push (where SSE is simpler and lighter).
</details>

<details>
<summary>85. [Intermediate] Compare REST (HTTP/1.1+JSON), gRPC (HTTP/2+Protobuf), and GraphQL.</summary>

- **Concise Answer:** **REST** uses HTTP verbs/URIs with human-readable JSON—universal browser/cache support, easy debugging, but can over/under-fetch. **gRPC** runs over HTTP/2 with binary **Protocol Buffers**, enforcing strict `.proto` contracts and supporting bidirectional streaming—ideal for low-latency internal microservices. **GraphQL** lets clients query exact nested fields in one request—great for BFFs/mobile UIs, harder to HTTP-cache and rate-limit.
- **Go Deeper:** Browser clients cannot call raw gRPC directly without `gRPC-Web` (via Envoy) because browsers don't expose raw HTTP/2 framing control to JS.
- **Likely Follow-Up:** Why is gRPC faster than REST/JSON? (Compact binary Protobuf serialization + HTTP/2 multiplexing + HPACK.)
- **Common Trap:** Putting gRPC directly on a public browser-facing API without a gateway/gRPC-Web proxy.
</details>

<details>
<summary>86. [Intermediate] Compare L4 Load Balancing vs. L7 Load Balancing and common algorithms.</summary>

- **Concise Answer:** **L4 Load Balancers** forward packets based on IP/Port (4-tuple) without decrypting TLS or parsing HTTP—ultra-high throughput and low latency (supports DSR). **L7 Load Balancers** terminate TCP/TLS, inspect HTTP paths/headers/cookies, and route intelligently (e.g., `/api` -> API pool, `/static` -> S3), enabling WAF, rate limiting, and canary splits. Algorithms: Round Robin, Weighted RR, Least Connections, Consistent Hashing.
- **Go Deeper:** **Power of Two Choices (P2C)** picks two random backends and chooses the one with fewer active connections—avoiding herd behavior without global state.
- **Likely Follow-Up:** When does Consistent Hashing matter in load balancing? (When backends maintain local in-memory caches or sticky WebSocket/stateful sessions.)
- **Common Trap:** Using Round Robin when request costs vary 100× (use Least Connections instead).
</details>

<details>
<summary>87. [Intermediate] How do Email protocols (SMTP, IMAP, POP3) and anti-spoofing (SPF, DKIM, DMARC) work?</summary>

- **Concise Answer:** **SMTP** (port 25 server-to-server; 587 submission) *pushes* email; **IMAP** (143/993) *syncs* folders across devices; **POP3** (110/995) downloads and typically deletes. **SPF** lists authorized sender IPs in DNS `TXT`; **DKIM** signs headers/body with a domain's private key (public key in DNS); **DMARC** enforces policy (`reject`/`quarantine`) and alignment between the `From:` header and SPF/DKIM.
- **Go Deeper:** SPF alone breaks on email forwarding because the forwarder's IP isn't in the original domain's SPF; DKIM survives forwarding if headers/body aren't altered.
- **Likely Follow-Up:** Which DNS record tells a sender which mail server accepts email for `example.com`? (`MX` record.)
- **Common Trap:** Confusing SMTP (sending/relaying) with IMAP/POP3 (retrieving).
</details>

<details>
<summary>88. [Intermediate] Why is Telnet insecure, and how does SSH (port 22) secure remote access?</summary>

- **Concise Answer:** Telnet sends keystrokes, passwords, and output in **cleartext** over TCP 23, vulnerable to passive sniffing and session hijacking. **SSH** negotiates an encrypted, integrity-protected channel (Diffie-Hellman key exchange + AEAD/symmetric cipher), verifies the server via host key fingerprints (TOFU or SSH CA), and authenticates users via asymmetric Ed25519/RSA keys.
- **Go Deeper:** SSH also supports **SFTP** (secure file transfer over SSH subsystem) and **port forwarding/tunneling** (`ssh -L` / `-D`).
- **Likely Follow-Up:** What is the "Host key verification failed" warning in SSH? (The server's public host key changed since your last connection—either the server was rebuilt or a MitM attack is occurring.)
- **Common Trap:** Thinking FTP over port 21 is encrypted; plain FTP is cleartext like Telnet (use SFTP or FTPS).
</details>

<details>
<summary>89. [Advanced] How does TLS 1.3 0-RTT Early Data work, and what is its security caveat?</summary>

- **Concise Answer:** On a repeat visit, a client uses a **PSK (Pre-Shared Key)** session ticket from the first visit to derive early encryption keys and send HTTP data in the very first `ClientHello` flight (**0-RTT**). The caveat is **replay attacks**: an attacker can capture and re-transmit that initial UDP/TCP packet, causing the server to execute the request twice—so 0-RTT must be strictly restricted to **idempotent `GET`** requests.
- **Go Deeper:** Servers also use single-use ticket caches or narrow time windows to limit replayability, though distributed anycast edges make global replay caches hard.
- **Likely Follow-Up:** Does 0-RTT have Forward Secrecy if the PSK ticket key is compromised? (No—0-RTT data is encrypted only under the PSK until the server's ephemeral `key_share` completes in the response.)
- **Common Trap:** Enabling 0-RTT on `POST /transfer` or GraphQL mutation endpoints.
</details>

<details>
<summary>90. [Advanced] What is HTTP Request Smuggling, and why do HTTP/2-to-HTTP/1.1 downgrades risk it?</summary>

- **Concise Answer:** HTTP Request Smuggling occurs when a front-end reverse proxy and a back-end origin server disagree on where one HTTP/1.1 request ends and the next begins (e.g., conflicting `Content-Length` vs. `Transfer-Encoding: chunked` parsing — `CL.TE` / `TE.CL`). When an edge proxy accepts HTTP/2 from clients and **downgrades** to HTTP/1.1 toward backends, improperly validated HTTP/2 headers (like injected `Transfer-Encoding` or CRLF) can smuggle a second hidden request inside the backend's shared connection.
- **Go Deeper:** Mitigations include using **HTTP/2 end-to-end** to backends, rejecting ambiguous `CL`+`TE` requests strictly per RFC 9112, and disabling backend TCP connection reuse for untrusted errors.
- **Likely Follow-Up:** Why does HTTP/2 natively prevent `CL`/`TE` smuggling? (HTTP/2 uses explicit binary frame lengths instead of text delimiters.)
- **Common Trap:** Assuming TLS prevents HTTP Request Smuggling; TLS terminates at the front-end proxy, where the parsing mismatch begins.
</details>

<details>
<summary>91. [Advanced] Explain how a CDN routes users (Anycast vs. Geo-DNS) and handles cache misses (Origin Shield).</summary>

- **Concise Answer:** CDNs route users to nearby edge PoPs using either **Anycast BGP** (all PoPs share one IP; BGP picks the nearest path) or **Geo-DNS** (authoritative DNS returns the closest PoP's IP based on client/EDNS0 IP). On a cache miss, instead of 100 edge PoPs slamming the origin, an **Origin Shield** (intermediate regional cache tier) collapses concurrent misses (**request coalescing**) into a single origin fetch.
- **Go Deeper:** Origin Shield dramatically increases cache hit ratios for long-tail content and protects origin databases from thundering herds.
- **Likely Follow-Up:** What is `stale-while-revalidate` in `Cache-Control`? (Serves an expired cached copy instantaneously while refreshing it asynchronously in the background.)
- **Common Trap:** Thinking a CDN only helps static files; edge TLS termination + persistent origin pools speed up dynamic APIs too.
</details>

<details>
<summary>92. [Basic] What is CORS, and why does the browser send an `OPTIONS` preflight request?</summary>

- **Concise Answer:** **CORS (Cross-Origin Resource Sharing)** is a browser security mechanism enforcing the Same-Origin Policy (matching scheme, host, port). For non-simple cross-origin requests (e.g., `PUT`/`DELETE`, `Authorization` header, or `application/json`), the browser first sends an **`OPTIONS` preflight** request asking the server (`Access-Control-Allow-Origin`, `Allow-Methods`) if the actual request is permitted.
- **Go Deeper:** Note that CORS is enforced *by the browser*—`curl` or server-to-server scripts ignore CORS completely, so CORS is never a substitute for server-side authentication.
- **Likely Follow-Up:** Why doesn't a simple `<form>` POST or `GET` trigger a preflight? (Backward compatibility with pre-CORS web forms, though servers still protect state changes with CSRF tokens / `SameSite` cookies.)
- **Common Trap:** Thinking CORS is a server-side firewall that blocks `curl` requests.
</details>

<details>
<summary>93. [Intermediate] What is OCSP Stapling, and why is it better than client-side OCSP?</summary>

- **Concise Answer:** Traditionally, a browser checked certificate revocation by contacting the CA's OCSP responder itself—adding latency, failing if the CA was down (soft-fail), and leaking the user's browsing history to the CA. With **OCSP Stapling**, the *web server* periodically fetches a signed, time-stamped OCSP response from the CA and "staples" it directly inside the TLS handshake.
- **Go Deeper:** Modern browsers increasingly complement/replace OCSP with compressed local revocation lists (CRLite / OneCRL) and short-lived certificates (e.g., 47–90 days).
- **Likely Follow-Up:** What happens if OCSP fails in "soft-fail" mode? (The browser accepts the certificate anyway—meaning attackers blocking OCSP could bypass revocation!)
- **Common Trap:** Confusing OCSP Stapling with HSTS.
</details>

<details>
<summary>94. [Intermediate] Compare `301`, `302`, `307`, and `308` HTTP redirects.</summary>

- **Concise Answer:** `301` (Permanent) and `302` (Found/Temporary) are legacy redirects where browsers historically rewrite `POST` requests to `GET` on redirect. **`308`** (Permanent) and **`307`** (Temporary) strictly preserve the original HTTP method and body (`POST` stays `POST`).
- **Go Deeper:** Search engines transfer SEO link equity on `301`/`308` permanent redirects and cache `301`/`308` aggressively in browsers.
- **Likely Follow-Up:** When should you use `307` instead of `302`? (When redirecting an API `POST`/`PUT` endpoint without losing the method or payload.)
- **Common Trap:** Returning `301`/`302` on a `POST` API and wondering why the redirected endpoint receives `GET` with an empty body.
</details>

<details>
<summary>95. [Advanced] How does HTTP/2 HPACK (and HTTP/3 QPACK) compress headers without CRIME/BREACH compression attacks?</summary>

- **Concise Answer:** General-purpose deflate/gzip compression across headers leaks secret tokens via compressed size differences (the CRIME attack). **HPACK** avoids this by using a static table of common headers, a per-connection **dynamic table** of previously seen headers (referenced by integer index), and static **Huffman encoding**—never running LZ77 cross-token matching across secrets and attacker input.
- **Go Deeper:** **QPACK** adapts HPACK for HTTP/3 over QUIC by decoupling header table updates onto unidirectional control streams so packet loss doesn't stall unrelated streams.
- **Likely Follow-Up:** Why can't HTTP/3 reuse HPACK directly? (HPACK requires strict in-order arrival of every frame to keep the dynamic table synchronized, which would re-introduce HoL blocking in QUIC.)
- **Common Trap:** Assuming HPACK uses standard `gzip` compression.
</details>

<details>
<summary>96. [Basic] What is the difference between a `CNAME` record and an `ALIAS`/`ANAME` record in DNS?</summary>

- **Concise Answer:** A standard **`CNAME`** maps an alias (`www.example.com`) to a canonical name (`cdn.provider.net`) and cannot coexist with other records—forbidding it at the zone apex (`example.com` has `NS`/`SOA`). **`ALIAS`/`ANAME`** (or Route53 Alias) is a DNS-provider feature that resolves the target behind the scenes and returns an `A`/`AAAA` record directly, working safely at the zone apex.
- **Go Deeper:** `CNAME` also adds an extra DNS lookup step if the target isn't in the same zone, whereas `ALIAS` returns the final IP immediately.
- **Likely Follow-Up:** Why does RFC 1034 forbid `CNAME` at `example.com`? (Because if `example.com` is a `CNAME`, all other record types like `MX`, `NS`, and `SOA` would be invalid/ignored.)
- **Common Trap:** Trying to create a `CNAME` for the root/apex domain in standard DNS.
</details>

<details>
<summary>97. [Intermediate] What is DNS TTL, and how do you do a zero-downtime IP migration?</summary>

- **Concise Answer:** DNS **TTL** (Time to Live, in seconds) dictates how long recursive resolvers and clients cache a DNS record. For a zero-downtime IP migration: (1) lower the TTL from e.g. `86400` (24h) to `60` seconds *at least 24 hours before* the cutover, (2) keep both old and new servers running during transition, (3) update the DNS `A` record to the new IP, and (4) raise TTL back up once traffic drains from the old IP.
- **Go Deeper:** Some poorly behaved resolvers ignore very low TTLs (< 30s) or clamp them, so keeping the old server alive for a drain window is essential.
- **Likely Follow-Up:** What is **negative caching** in DNS? (Caching `NXDOMAIN` responses for a duration controlled by the `SOA` record's minimum TTL field.)
- **Common Trap:** Lowering the TTL *at the same time* as changing the IP—existing caches still hold the old record for the full previous 24-hour TTL!
</details>

<details>
<summary>98. [Intermediate] Explain Sticky Sessions (Session Affinity) in Load Balancers and their trade-offs.</summary>

- **Concise Answer:** Sticky sessions route all requests from the same client (via L7 cookie or L4 source IP hash) to the same backend server. While required for legacy apps storing session state in local server RAM, they cause **uneven load distribution** (especially behind corporate NATs where 1,000 users share 1 IP) and lose user sessions if that backend crashes.
- **Go Deeper:** Modern cloud-native architectures externalize session state to **Redis** or stateless **JWTs** so load balancers can route any request to any healthy node.
- **Likely Follow-Up:** Why is cookie-based stickiness better than IP-hash stickiness? (Mobile users switch IPs between Wi-Fi/5G, and office users share one NAT IP.)
- **Common Trap:** Turning on sticky sessions for a stateless REST API, reducing resilience during rolling deploys.
</details>

<details>
<summary>99. [Advanced] What is mTLS (Mutual TLS), and where is it used?</summary>

- **Concise Answer:** In standard TLS, only the server presents a certificate to prove its identity. In **mTLS (Mutual TLS)**, the server also sends a `CertificateRequest` and the **client** must present a valid X.509 client certificate and sign the handshake transcript—providing strong cryptographic mutual authentication without passwords or API keys.
- **Go Deeper:** mTLS is the backbone of **service meshes** (Istio/Linkerd), **Zero Trust** corporate access, and **Open Banking / B2B** APIs.
- **Likely Follow-Up:** How do service meshes manage thousands of short-lived mTLS certs? (Automated control planes like SPIFFE/SPIRE or `istiod` rotate 24-hour workload certs automatically.)
- **Common Trap:** Confusing mTLS (client X.509 cert authentication at TLS layer) with OAuth/JWT (bearer tokens at HTTP layer).
</details>

<details>
<summary>100. [Advanced] What is `103 Early Hints`, and how does it improve page load performance?</summary>

- **Concise Answer:** `103 Early Hints` is an informational HTTP status code a server/CDN sends *while* the origin is still generating the main `200 OK` HTML response. It carries `Link: </style.css>; rel=preload` headers so the browser starts fetching critical CSS/JS/fonts during server "think time" rather than sitting idle.
- **Go Deeper:** Works over HTTP/2 and HTTP/3; browsers ignore `103` over HTTP/1.1 due to parser compatibility risks.
- **Likely Follow-Up:** Why did `103 Early Hints` succeed where HTTP/2 Server Push failed? (Preload lets the browser check its *own* cache first, avoiding wasting bandwidth pushing assets the client already cached.)
- **Common Trap:** Thinking `103` terminates the HTTP response; the final `200 OK` still follows on the same stream.
</details>

---

### Topic 6: Network Security & Cryptography in Transit (Q101–Q120)

<details>
<summary>101. [Basic] Compare Stateless Packet Filters vs. Stateful Firewalls vs. Next-Gen Firewalls (NGFW).</summary>

- **Concise Answer:** **Stateless filters** (like cloud NACLs) inspect each packet in isolation by 5-tuple, requiring explicit rules for both inbound and outbound return ephemeral ports. **Stateful firewalls** (like Security Groups) track connection state (`SYN` -> `ESTABLISHED`) and auto-permit return traffic. **NGFWs** add Layer-7 application awareness, TLS inspection, and integrated IPS/threat intelligence.
- **Go Deeper:** Stateful firewalls can still be bypassed if an application tunnels malicious traffic over an allowed port (e.g., DNS tunneling over UDP 53), which NGFW/DPI catches.
- **Likely Follow-Up:** Why do high-speed core routers still use stateless ACLs? (Stateless rules execute in hardware TCAM at terabit speeds without tracking millions of connection states.)
- **Common Trap:** Forgetting outbound ephemeral ports on a stateless NACL.
</details>

<details>
<summary>102. [Basic] What is the difference between IDS and IPS?</summary>

- **Concise Answer:** An **IDS (Intrusion Detection System)** sits out-of-band (receiving mirrored SPAN/TAP traffic), inspects packets for attack signatures or anomalies, and **alerts** security teams without touching live traffic. An **IPS (Intrusion Prevention System)** sits **inline** in the traffic path and actively **drops or resets** malicious packets in real time.
- **Go Deeper:** An IPS must be ultra-reliable (fail-open or HA pair) and tuned carefully, because a false positive in IPS breaks production traffic, whereas an IDS false positive only creates alert noise.
- **Likely Follow-Up:** Compare signature-based vs. anomaly-based detection. (Signature catches known attacks fast with low false positives; anomaly catches zero-days via baseline deviation but has higher false positives.)
- **Common Trap:** Saying an IDS blocks attacks; IDS only detects and alerts.
</details>

<details>
<summary>103. [Basic] What is a VPN, and compare IPsec vs. SSL/TLS VPN vs. WireGuard.</summary>

- **Concise Answer:** A VPN creates an encrypted, authenticated tunnel over an untrusted network (like the Internet). **IPsec (IKEv2 + ESP)** operates at Layer 3 (standard for site-to-site enterprise gateways). **SSL/TLS VPNs** (like OpenVPN) run over TCP/UDP 443, traversing restrictive NAT/firewalls easily. **WireGuard** is a modern, minimal (~4,000 LoC) Layer-3 kernel VPN using Noise protocol + ChaCha20/Curve25519 for superior speed and simplicity.
- **Go Deeper:** Running a TCP-based VPN (like OpenVPN over TCP) to tunnel TCP traffic causes **TCP-over-TCP meltdown** under packet loss because both layers run independent retransmission timers—always prefer UDP for VPN tunnels.
- **Likely Follow-Up:** Compare IPsec **Transport Mode** vs. **Tunnel Mode**. (Transport encrypts only the IP payload for host-to-host; Tunnel encrypts the *entire* original IP packet inside a new outer IP header for site-to-site gateways.)
- **Common Trap:** Running OpenVPN over TCP by default when UDP is available.
</details>

<details>
<summary>104. [Intermediate] Explain the conceptual difference between DoS and DDoS, and classify Volumetric, Protocol, and Application-layer attacks.</summary>

- **Concise Answer:** DoS uses one source; **DDoS** uses a distributed botnet of thousands of compromised devices. **Volumetric** attacks (e.g., UDP/DNS/NTP amplification) saturate link bandwidth; **Protocol** attacks (`SYN` floods) exhaust server/firewall connection state tables; **Application-layer (L7)** attacks (e.g., HTTP floods on expensive search/login endpoints) exhaust app CPU/DB connections with small bandwidth.
- **Go Deeper:** Amplification attacks exploit stateless UDP protocols where a tiny spoofed request (with victim's IP as Source IP) triggers a 50× larger response sent to the victim—prevented by **BCP 38 / uRPF** source-IP validation at ISPs.
- **Likely Follow-Up:** How do CDNs/Anycast scrubbing centers absorb multi-Tbps volumetric DDoS? (Anycast spreads attack traffic across dozens of global PoPs, dropping bad traffic at the edge before it reaches the origin.)
- **Common Trap:** Thinking an L7 WAF alone stops a 500 Gbps volumetric UDP flood saturating your ISP pipe upstream.
</details>

<details>
<summary>105. [Intermediate] How does DNS Cache Poisoning work conceptually, and how do source-port randomization and DNSSEC prevent it?</summary>

- **Concise Answer:** In DNS cache poisoning (Kaminsky-style), an attacker races forged `DNS Reply` packets to a recursive resolver before the real authoritative server responds, injecting a fake IP into the resolver's cache. **Source-port randomization** (combining 16-bit Transaction ID + 16-bit random UDP source port = 32 bits of entropy) makes guessing both impractical, while **DNSSEC** cryptographically signs records so forged replies fail signature validation.
- **Go Deeper:** Before 2008, many resolvers used a fixed UDP source port, leaving only a 16-bit Transaction ID (65,536 guesses) vulnerable to rapid brute force.
- **Likely Follow-Up:** Does DoH/DoT between client and resolver stop poisoning between the resolver and authoritative server? (No—upstream DNSSEC is needed for end-to-end record authenticity.)
- **Common Trap:** Thinking DNSSEC encrypts DNS traffic; it signs records for integrity/authenticity.
</details>

<details>
<summary>106. [Intermediate] Compare WPA2-Personal, WPA2-Enterprise, and WPA3 Wi-Fi security.</summary>

- **Concise Answer:** **WPA2-Personal** uses a shared Pre-Shared Key (PSK) with 4-way handshake, vulnerable to offline dictionary attacks if an attacker captures the handshake. **WPA2-Enterprise** uses **802.1X + RADIUS** so each user has unique credentials/certs. **WPA3** replaces PSK with **SAE (Simultaneous Authentication of Equals / Dragonfly)**, preventing offline dictionary attacks, provides Forward Secrecy, and mandates Protected Management Frames (PMF) against deauth floods.
- **Go Deeper:** Even on open/public Wi-Fi, WPA3's **OWE (Opportunistic Wireless Encryption)** encrypts individual client-to-AP radio traffic without a password.
- **Likely Follow-Up:** Why was WEP completely broken? (Tiny 24-bit IVs in RC4 repeated quickly, allowing key recovery in minutes.)
- **Common Trap:** Using WPA2-Personal with one shared password across a 200-person company (when one employee leaves, everyone needs a new password).
</details>

<details>
<summary>107. [Intermediate] What is Zero Trust Network Architecture (ZTNA), and why does it replace "castle-and-moat" security?</summary>

- **Concise Answer:** Traditional "castle-and-moat" networks trusted everything inside the corporate LAN/VPN perimeter, allowing attackers who breached one laptop to move laterally across internal servers. **Zero Trust ("Never trust, always verify")** assumes the internal network is hostile: every request is authenticated, authorized per least privilege, device-posture checked, and encrypted (mTLS/HTTPS) regardless of network location.
- **Go Deeper:** NIST SP 800-207 defines Zero Trust around a Policy Engine / Policy Decision Point (PDP) and Policy Enforcement Point (PEP) evaluating identity + device health dynamically.
- **Likely Follow-Up:** Does Zero Trust mean you remove all firewalls and VLANs? (No—micro-segmentation and firewalls remain essential enforcement points.)
- **Common Trap:** Treating Zero Trust as a single product you buy rather than an architectural model.
</details>

<details>
<summary>108. [Advanced] Explain Post-Quantum Cryptography (PQC) migration in networking (NIST FIPS 203/204 & IR 8547).</summary>

- **Concise Answer:** Quantum computers running Shor's algorithm threaten classical RSA and ECC key exchange/signatures, creating a "harvest now, decrypt later" risk for recorded TLS/VPN traffic. NIST standardized **FIPS 203 (ML-KEM)** for key encapsulation and **FIPS 204 (ML-DSA)** for digital signatures (with **NIST IR 8547** targeting classical RSA/ECC deprecation after 2030 and disallowance after 2035). TLS 1.3 deployments use **hybrid key exchange** (e.g., `X25519 + ML-KEM-768`) to get both classical and post-quantum security today.
- **Go Deeper:** `ML-KEM-768` has a 1,184 B public key and 1,088 B ciphertext—larger than X25519's 32 B, which fits cleanly in 1–2 packets in TLS 1.3 `ClientHello`, though large `ML-DSA-65` signatures (3,309 B) require attention to handshake fragmentation.
- **Likely Follow-Up:** Why do symmetric ciphers like AES-256 not need replacement? (Grover's algorithm only halves effective symmetric key bits, so AES-256 retains ~128-bit quantum security.)
- **Common Trap:** Waiting until quantum computers exist to protect long-lived secrets—recorded traffic today can be decrypted retroactively.
</details>

<details>
<summary>109. [Advanced] What is a DMZ (Demilitarized Zone) / Screened Subnet, and how is it built?</summary>

- **Concise Answer:** A DMZ is an isolated perimeter subnet (placed between an external firewall and an internal firewall, or on a 3-legged firewall) hosting public-facing services like web servers, mail relays, and reverse proxies. If a public web server in the DMZ is compromised, strict firewall rules block it from initiating connections into the internal corporate/database network.
- **Go Deeper:** In cloud VPCs, the **public subnet** (hosting ALBs/bastions) acts as the DMZ, while **private subnets** hold app servers and databases.
- **Likely Follow-Up:** Should a database ever sit in the DMZ? (Never—only stateless/proxy tiers exposed to the Internet belong in the DMZ.)
- **Common Trap:** Allowing unrestricted `DMZ -> Internal LAN` traffic, which defeats the entire purpose of the DMZ.
</details>

<details>
<summary>110. [Advanced] How does BGP Flowspec or RTBH (Remotely Triggered Black Hole) mitigate DDoS?</summary>

- **Concise Answer:** **RTBH** lets a network advertise a victim `/32` IP with a special BGP community so upstream ISP edge routers route all traffic for that IP to `Null0` (dropping it before it saturates customer links—sacrificing the victim IP to save the rest of the network). **BGP Flowspec** distributes finer-grained L3/L4 firewall rules (e.g., "drop UDP src-port 53 > 10 Mbps to victim IP") via BGP to drop only attack traffic while keeping legitimate HTTP/443 alive.
- **Go Deeper:** Flowspec must be tightly scoped and authenticated to prevent a misconfigured rule from blackholing unintended traffic.
- **Likely Follow-Up:** What is the downside of classic RTBH? (It takes the targeted service completely offline.)
- **Common Trap:** Confusing RTBH (drops all traffic to the IP) with Scrubbing/Flowspec (filters only malicious traffic).
</details>


---

### Topic 7: Modern Networking — SDN, NFV, Cloud VPC & IoT (Q111–Q130)

<details>
<summary>111. [Basic] What is SDN, and how do Control Plane and Data Plane differ?</summary>

- **Concise Answer:** SDN (Software-Defined Networking) separates the **control plane** (deciding routing/forwarding policies) from the **data plane** (forwarding packets at line rate), moving control logic into a logically centralized **SDN controller**. Switches become programmable forwarding elements managed via Southbound APIs (OpenFlow, P4Runtime).
- **Go Deeper:** Applications program the controller via Northbound APIs (REST/gRPC), enabling automated traffic engineering across the entire fabric.
- **Likely Follow-Up:** Does the SDN controller forward every packet? (No—only table-miss packets in reactive mode; normal packets stay in the switch ASIC data plane.)
- **Common Trap:** Confusing SDN with NFV.
</details>

<details>
<summary>112. [Basic] What is NFV, and how do VNFs/CNFs replace hardware middleboxes?</summary>

- **Concise Answer:** Network Functions Virtualization (NFV) replaces dedicated proprietary hardware appliances (firewalls, NATs, load balancers, 5G cores) with software **VNFs** (VMs) or **CNFs** (containers) running on commodity x86/ARM servers. This reduces CapEx/lock-in and allows elastic scaling via orchestration (MANO/Kubernetes).
- **Go Deeper:** Kernel-bypass technologies like **DPDK**, **SR-IOV**, and **SmartNICs/DPUs** give software VNFs near-ASIC packet-per-second throughput.
- **Likely Follow-Up:** What is Service Function Chaining (SFC)? (Steering packets sequentially through an ordered chain of VNFs, such as Firewall -> IDS -> Load Balancer.)
- **Common Trap:** Thinking NFV requires SDN (or vice versa); they are independent and complementary.
</details>

<details>
<summary>113. [Basic] In a cloud VPC, what makes a subnet "public" vs. "private"?</summary>

- **Concise Answer:** A subnet's route table determines whether it is public or private. A **public subnet** routes `0.0.0.0/0` to an **Internet Gateway (IGW)**, allowing bidirectional Internet traffic for instances with public IPs. A **private subnet** has no IGW route—it routes `0.0.0.0/0` to a **NAT Gateway** (for outbound-only Internet) or has no Internet route at all.
- **Go Deeper:** NAT Gateways themselves must be deployed inside a *public* subnet so they can reach the IGW.
- **Likely Follow-Up:** Why deploy one NAT Gateway per Availability Zone? (For high availability and to avoid cross-AZ data transfer charges.)
- **Common Trap:** Putting a NAT Gateway inside the private subnet it serves.
</details>

<details>
<summary>114. [Basic] Compare Cloud Security Groups vs. Network ACLs (NACLs).</summary>

- **Concise Answer:** **Security Groups** attach to ENIs/instances, are **stateful** (return traffic auto-allowed), and support allow rules only. **Network ACLs** attach to subnets, are **stateless** (must explicitly allow both inbound and outbound ephemeral ports), and evaluate numbered allow/deny rules in ascending order.
- **Go Deeper:** Use Security Groups for granular tier-to-tier rules (`ALB-SG -> App-SG -> DB-SG`) and NACLs for broad subnet guardrails or explicit IP blocklists.
- **Likely Follow-Up:** Which evaluates inbound traffic from the Internet first? (The subnet's NACL first, then the instance's Security Group.)
- **Common Trap:** Opening port 443 inbound on a NACL while forgetting to open outbound ephemeral ports (`1024–65535`).
</details>

<details>
<summary>115. [Intermediate] Compare VPC Peering vs. Transit Gateway vs. PrivateLink.</summary>

- **Concise Answer:** **VPC Peering** is a 1:1 non-transitive L3 link between two non-overlapping VPCs (best for 2–3 high-throughput VPCs). **Transit Gateway** is a transitive hub-and-spoke router connecting many VPCs and on-prem VPN/Direct Connect links. **PrivateLink** exposes a specific service uni-directionally via a local ENI, working even across **overlapping CIDRs**.
- **Go Deeper:** Full-mesh peering among $N$ VPCs requires $N(N-1)/2$ links; Transit Gateway requires only $N$ attachments.
- **Likely Follow-Up:** If VPC A peers with B and B peers with C, can A reach C? (No—VPC Peering is strictly non-transitive.)
- **Common Trap:** Designing a hub-and-spoke network using VPC Peering instead of a Transit Gateway.
</details>

<details>
<summary>116. [Intermediate] How do cloud providers isolate two tenants running identical `10.0.0.0/16` CIDRs on the same physical host?</summary>

- **Concise Answer:** Cloud fabrics use SDN **overlay encapsulation** (VXLAN, GENEVE, or custom Nitro/Andromeda hardware offload). Every VM packet is tagged with a unique VPC/tenant ID and wrapped in an outer header using physical host underlay IPs; the destination hypervisor/DPU strips the outer header only after verifying tenant membership.
- **Go Deeper:** Hypervisors also intercept ARP requests via **proxy ARP** using SDN controller tables, preventing L2 broadcast storms across the cloud data center.
- **Likely Follow-Up:** Why can't cloud regions use standard 802.1Q VLANs for tenant isolation? (802.1Q only supports 4,094 VLANs, whereas VXLAN/GENEVE have 24-bit VNIs supporting 16+ million isolated networks.)
- **Common Trap:** Assuming cloud VPCs use physical VLANs per customer across the region.
</details>

<details>
<summary>117. [Intermediate] Compare MQTT vs. CoAP for IoT deployments.</summary>

- **Concise Answer:** **MQTT** is a binary **pub-sub** protocol over **TCP** (ports 1883/8883 TLS) with a 2-byte min header, ideal for one-to-many cloud telemetry fan-out and NAT/firewall traversal. **CoAP** (RFC 7252) is a binary **RESTful request-response** protocol over **UDP** (ports 5683/5684 DTLS) with a 4-byte min header, ideal for ultra-constrained sleeping sensors without TCP handshake overhead.
- **Go Deeper:** CoAP pairs naturally with **6LoWPAN** on IEEE 802.15.4 mesh networks (127-byte max frames) and maps cleanly to HTTP via proxies.
- **Likely Follow-Up:** How does CoAP achieve reliability over UDP? (Confirmable `CON` messages with exponential-backoff retransmissions until `ACK`.)
- **Common Trap:** Saying CoAP is pub-sub or MQTT runs over UDP by default.
</details>

<details>
<summary>118. [Intermediate] Explain MQTT QoS 0, 1, 2, Last Will and Testament (LWT), and Retained Messages.</summary>

- **Concise Answer:** **QoS 0** = at most once (fire-and-forget); **QoS 1** = at least once (`PUBACK`, duplicates possible); **QoS 2** = exactly once (4-step handshake). **LWT** is a pre-registered message the broker publishes automatically if a client disconnects ungracefully. **Retained Messages** store the last payload on a topic so new subscribers receive the latest state immediately.
- **Go Deeper:** Many high-scale systems prefer QoS 1 + idempotent consumers over QoS 2 to avoid the 4-packet overhead.
- **Likely Follow-Up:** Does MQTT QoS 2 guarantee end-to-end delivery if a subscriber subscribes at QoS 0? (No—QoS is negotiated per hop, so the broker-to-subscriber leg downgrades to QoS 0.)
- **Common Trap:** Thinking LWT fires on a clean `DISCONNECT` (it only fires on unexpected drops/keepalive timeouts).
</details>

<details>
<summary>119. [Intermediate] What is SD-WAN, and how does it improve on traditional MPLS?</summary>

- **Concise Answer:** SD-WAN builds encrypted IPsec overlays across multiple commodity WAN circuits (broadband, 5G, MPLS) managed by a central controller. It continuously measures per-link loss, latency, and jitter, steering critical apps (VoIP) over the cleanest path while offloading bulk/SaaS traffic locally—cutting MPLS costs and enabling Zero-Touch Provisioning.
- **Go Deeper:** Unlike legacy active/passive backup links that sit idle, SD-WAN uses all circuits actively with sub-second brownout failover.
- **Likely Follow-Up:** Does SD-WAN replace physical ISP circuits? (No—it is a software overlay running on top of physical ISP links.)
- **Common Trap:** Claiming SD-WAN guarantees end-to-end Internet latency SLAs without dedicated circuits.
</details>

<details>
<summary>120. [Advanced] Explain VXLAN vs. VLAN and why VXLAN needs MTU adjustment.</summary>

- **Concise Answer:** VLANs (802.1Q) have a 12-bit ID (4,094 networks) and require L2 spanning across switches. **VXLAN** encapsulates full L2 Ethernet frames inside **UDP/IP** packets with a 24-bit VNI (16.7 million networks), allowing L2 overlays to span any L3 Spine-Leaf IP fabric. Because VXLAN adds 50 bytes of outer headers (14 Eth + 20 IP + 8 UDP + 8 VXLAN), underlay MTU must be $\ge 1550$ bytes (typically 9000 jumbo) or inner VM MTU must shrink to 1450.
- **Go Deeper:** Pairing VXLAN with **BGP EVPN** control plane eliminates multicast/flood-and-learn overhead by distributing MAC/IP reachability via BGP.
- **Likely Follow-Up:** What happens if the underlay MTU is 1500 and inner VMs send 1500-byte packets over VXLAN? (Fragmentation or silent PMTUD black holes.)
- **Common Trap:** Forgetting the 50-byte VXLAN encapsulation overhead when sizing data-center MTUs.
</details>

<details>
<summary>121. [Basic] Why do cloud providers reserve 5 IPs per VPC subnet instead of 2?</summary>

- **Concise Answer:** Beyond the standard network (`.0`) and broadcast (`.255`) addresses, cloud providers (e.g., AWS) reserve 3 additional IPs: `.1` for the virtual VPC router, `.2` for the VPC DNS resolver, and `.3` for future use—leaving $2^h - 5$ usable host IPs.
- **Go Deeper:** A `/28` subnet has 16 total IPs but only 11 usable IPs in AWS.
- **Likely Follow-Up:** Can you resize a VPC subnet CIDR after creation? (No—you must create a new subnet and migrate resources, though you can add secondary CIDRs to a VPC.)
- **Common Trap:** Calculating $2^h - 2$ in cloud architecture sizing and running short of IPs.
</details>

<details>
<summary>122. [Intermediate] Compare proactive vs. reactive SDN flow installation.</summary>

- **Concise Answer:** In **reactive** mode, switches punt unknown first packets (`Packet-In`) to the controller to install rules on demand—adding first-packet latency and risking controller overload during port scans/DDoS. In **proactive** mode, the controller pre-populates forwarding rules before traffic arrives, keeping all packets in the fast hardware data plane.
- **Go Deeper:** Production SDN fabrics (like Google B4 or cloud VPCs) use proactive or hybrid rule installation with clustered controllers.
- **Likely Follow-Up:** How do switches protect the controller from `Packet-In` floods? (Control-plane policing / rate-limiting punt queues.)
- **Common Trap:** Assuming SDN controllers process every packet in real time.
</details>

<details>
<summary>123. [Intermediate] How does Wi-Fi roaming work across multiple Access Points with the same SSID?</summary>

- **Concise Answer:** Multiple APs broadcast the same **SSID** (network name) on non-overlapping channels, forming an Extended Service Set (ESS). The *client device* (not the AP) decides when to roam based on dropping RSSI, scans neighbor channels, and re-associates to a stronger AP; fast roaming (**802.11r/k/v**) pre-authenticates keys and shares neighbor reports to cut handoff glitches below 50 ms for VoIP.
- **Go Deeper:** Unlike cellular networks (where the *network* commands handover), Wi-Fi roaming is **client-driven**, which is why overly high AP TX power causes "sticky clients."
- **Likely Follow-Up:** Why do APs on 2.4 GHz use only channels 1, 6, and 11? (They are the only three mutually non-overlapping 20 MHz channels in the 2.4 GHz band.)
- **Common Trap:** Thinking the Wi-Fi AP forces the phone to roam like a cellular tower does.
</details>

<details>
<summary>124. [Intermediate] What is 6LoWPAN, and why does CoAP pair with it?</summary>

- **Concise Answer:** IEEE 802.15.4 wireless links (Zigbee/Thread) have a max frame size of only **127 bytes**, leaving little room after a 40-byte IPv6 header. **6LoWPAN** is an adaptation layer that compresses IPv6 + UDP headers down to a few bytes and handles fragmentation, letting **CoAP** (4-byte header) run end-to-end IPv6 REST on tiny mesh sensors.
- **Go Deeper:** Matter smart-home devices use Thread (802.15.4 + 6LoWPAN) for low-power mesh networking.
- **Likely Follow-Up:** Does 6LoWPAN work with IPv4? (No—it is specifically designed for IPv6.)
- **Common Trap:** Calling 6LoWPAN an application-layer protocol.
</details>

<details>
<summary>125. [Advanced] How does eBPF / XDP accelerate cloud-native networking and Kubernetes CNIs (e.g., Cilium)?</summary>

- **Concise Answer:** Traditional Kubernetes `kube-proxy` uses linear `iptables` chains that degrade ($O(N)$) at thousands of Services, and standard Linux networking allocates heavy `sk_buff` structures. **eBPF** runs sandboxed verified bytecode inside kernel hooks using $O(1)$ hash maps, while **XDP (eXpress Data Path)** processes packets right at the NIC driver before `sk_buff` allocation—enabling multi-million-pps DDoS drops and fast service load balancing.
- **Go Deeper:** Cilium replaces `iptables` with eBPF maps for Service routing, NetworkPolicy enforcement, and kube-proxy-less DSR.
- **Likely Follow-Up:** Why is eBPF safer than loading custom kernel modules? (The in-kernel **eBPF Verifier** proves termination, bounded loops, and memory safety before loading.)
- **Common Trap:** Thinking eBPF runs in user space; eBPF programs run in kernel space, managed from user space.
</details>

<details>
<summary>126. [Basic] What is a VPC Flow Log, and what can (and cannot) it tell you?</summary>

- **Concise Answer:** VPC Flow Logs capture metadata about IP traffic going to and from network interfaces in a VPC (Src/Dst IP, ports, protocol, packets/bytes, and `ACCEPT`/`REJECT` by Security Group or NACL). They **cannot** inspect packet payloads (HTTP URLs, TLS SNI, DNS names)—use `tcpdump` or L7 proxy logs for payload inspection.
- **Go Deeper:** Flow Logs are invaluable for spotting asymmetric routing, NACL `REJECT`s, or unexpected outbound C2 traffic.
- **Likely Follow-Up:** Are VPC Flow Logs real-time synchronous captures? (No—they aggregate flows over capture windows of ~1–10 minutes.)
- **Common Trap:** Expecting VPC Flow Logs to show HTTP `404` or `500` status codes.
</details>

<details>
<summary>127. [Intermediate] What is SNAT port exhaustion in a cloud NAT Gateway, and how do you fix it?</summary>

- **Concise Answer:** A NAT Gateway translates private IPs to its public IP using ephemeral ports (~55,000–64,000 ports per destination IP:port tuple). If thousands of containers hammer the same external API simultaneously, all ports fill up and new connections drop silently. Fixes: attach **multiple Elastic/Public IPs** to the NAT Gateway, shard across AZs, enable HTTP/2 connection pooling, or use **VPC Endpoints / PrivateLink** for cloud APIs.
- **Go Deeper:** Note that the limit is per `(NAT Public IP, Destination IP, Destination Port, Protocol)` tuple, not global across all Internet destinations.
- **Likely Follow-Up:** How does HTTP/2 multiplexing reduce SNAT port pressure? (Reuses 1 TCP connection for hundreds of concurrent requests instead of opening hundreds of TCP connections.)
- **Common Trap:** Scaling up backend EC2 instances when the actual bottleneck is NAT Gateway SNAT port exhaustion.
</details>

<details>
<summary>128. [Intermediate] Compare Gateway Endpoints vs. Interface Endpoints (PrivateLink) in AWS VPC.</summary>

- **Concise Answer:** **Gateway Endpoints** (supported only for S3 and DynamoDB) add a prefix-list route directly into your VPC route table at **zero hourly/per-GB cost**. **Interface Endpoints (PrivateLink)** create a private-IP ENI inside your subnet (with a small hourly + per-GB fee) and work for dozens of AWS services, SaaS providers, and cross-VPC internal services—even over Direct Connect/VPN.
- **Go Deeper:** Gateway Endpoints cannot be accessed from on-premises over VPN/Direct Connect directly (you need an Interface Endpoint for S3 on-prem access).
- **Likely Follow-Up:** Which one should you use for EC2-to-S3 traffic inside the same region? (Gateway Endpoint—it's free and fast!)
- **Common Trap:** Paying for a NAT Gateway or S3 Interface Endpoint for intra-VPC S3 traffic when a free Gateway Endpoint suffices.
</details>

<details>
<summary>129. [Advanced] How does 5G Network Slicing work end-to-end?</summary>

- **Concise Answer:** Network Slicing partitions a single physical 5G infrastructure (RAN + Transport + 5GC) into multiple isolated logical end-to-end virtual networks (**slices**), each tailored to a specific SLA: e.g., an **eMBB** slice for high-bandwidth video, a **URLLC** slice with edge UPF and priority scheduling for factory robotics, and an **mMTC** slice for millions of low-power IoT meters.
- **Go Deeper:** Each slice is identified by **S-NSSAI** (Single Network Slice Selection Assistance Information) and enforces isolated QoS, security, and dedicated/shared AMF/SMF/UPF instances.
- **Likely Follow-Up:** How is slicing different from basic VLANs? (Slicing spans radio scheduling, transport QoS, and dedicated cloud-native core functions end-to-end.)
- **Common Trap:** Thinking network slicing requires separate physical cell towers per slice.
</details>

<details>
<summary>130. [Advanced] What is MQTT 5.0 Shared Subscriptions, and why is it critical for backend scaling?</summary>

- **Concise Answer:** In standard MQTT, if 5 backend consumer instances subscribe to `sensors/+/temp`, the broker sends *every* message to all 5 instances (5× duplicate processing). MQTT 5.0 **Shared Subscriptions** (`$share/<group>/<topic>`) instruct the broker to load-balance each message to *one* consumer in the group, enabling horizontal worker scaling.
- **Go Deeper:** It mimics Kafka consumer groups directly inside the MQTT broker without needing an extra Kafka bridge for moderate workloads.
- **Likely Follow-Up:** What is Topic Aliasing in MQTT 5.0? (Mapping a long topic string to a 2-byte integer ID to save bytes on repeated publishes.)
- **Common Trap:** Deploying 10 stateless MQTT worker replicas on the same regular topic and processing every IoT event 10 times.
</details>

---

### Topic 8: End-to-End Scenarios & Troubleshooting (Q131–Q150)

<details>
<summary>131. [Basic] Summarize "What happens when you type a URL" in 30 seconds.</summary>

- **Concise Answer:** The browser parses the URL, checks its HTTP cache and HSTS (upgrading HTTP to HTTPS), and resolves the domain to an IP via DNS. Using the OS routing table and ARP for the default gateway's MAC, it opens a TCP connection (3-way handshake) and negotiates TLS 1.3 (or 1 RTT combined via QUIC for HTTP/3). It sends an HTTP `GET`, receives the HTML response, and builds the DOM/CSSOM to paint the page.
- **Go Deeper:** Always tailor depth to the interviewer: offer the 30-second roadmap first, then ask which phase (DNS, TLS, TCP, BGP, or Browser) they want to zoom into.
- **Likely Follow-Up:** Which step happens first: DNS or TCP? (DNS—you need the IP before opening a TCP socket.)
- **Common Trap:** Skipping ARP/L2 framing or putting TLS before TCP.
</details>

<details>
<summary>132. [Basic] As a packet travels through 3 routers from Home PC to Web Server, which headers stay the same and which change?</summary>

- **Concise Answer:** **Source and Destination MAC** addresses change at *every* router hop (stripped and rewritten for the next link). **TTL** decrements by 1 at every router (forcing IPv4 header checksum recomputation). **Destination IP** stays constant end-to-end, while **Source IP** (and Source Port) stays constant *except* at the home NAT router, which rewrites private IP/port to public IP/port.
- **Go Deeper:** Layer-2 switches along the path leave *all* L2 and L3 fields completely untouched.
- **Likely Follow-Up:** What happens if TTL reaches 0 at Router 2? (Router 2 drops the packet and sends ICMP `Time Exceeded` back to the source.)
- **Common Trap:** Saying the Source MAC stays the same all the way to the web server.
</details>

<details>
<summary>133. [Basic] A user can `ping 1.1.1.1` but cannot browse `https://example.com`. Diagnose.</summary>

- **Concise Answer:** `ping 1.1.1.1` proves L1/L2, DHCP/IP, default gateway, NAT, and L3 Internet routing all work. The failure is either **DNS resolution** (check with `dig example.com` and inspect `/etc/resolv.conf` or UDP/53 blocks) or **TCP port 443 / proxy** blocking (check with `nc -zv 93.184.216.34 443` or `curl -v`).
- **Go Deeper:** If `dig example.com` fails while `dig @1.1.1.1 example.com` succeeds, the local/ISP DNS server is down or misconfigured.
- **Likely Follow-Up:** What if `curl` works by IP (`curl -k https://93.184.216.34`) with `-H "Host: example.com"`? (Confirms 100% that DNS is the sole culprit.)
- **Common Trap:** Rebooting switches or checking Ethernet cables when `ping 1.1.1.1` already succeeded.
</details>

<details>
<summary>134. [Intermediate] Explain how to interpret `Connection refused` vs. `Connection timed out` in `curl`.</summary>

- **Concise Answer:** `Connection refused` returns immediately because the packet reached the destination host and the kernel replied with a TCP **`RST`**—meaning no process is listening on that IP:port (or it's bound to `127.0.0.1`). `Connection timed out` hangs (~127s on Linux) because `SYN` packets received no reply—usually a stateful firewall/Security Group silently dropping packets, or a dead/unroutable host.
- **Go Deeper:** On Linux, `tcp_syn_retries = 6` spaces `SYN` retries at $1+2+4+8+16+32+64 = 127\text{s}$.
- **Likely Follow-Up:** Which command on the target host proves whether a process is listening on `0.0.0.0` vs. `127.0.0.1`? (`sudo ss -tulnp | grep <port>`.)
- **Common Trap:** Opening a firewall port when the real error is `Connection refused` (the firewall already let the `SYN` through!).
</details>

<details>
<summary>135. [Intermediate] Why does `mtr` show 60% packet loss at Hop 3, but 0% packet loss at Hops 4, 5, and the destination?</summary>

- **Concise Answer:** Hop 3 is **not** dropping transit traffic—if it were, Hops 4, 5, and the destination would also show $\ge 60\%$ loss. Hop 3's router simply rate-limits its own control-plane CPU from generating ICMP `Time Exceeded` replies (CoPP) while forwarding 100% of transit packets in hardware.
- **Go Deeper:** Real packet loss starts at a hop and persists all the way down to the final destination.
- **Likely Follow-Up:** What if Hop 3 shows high latency (150 ms) while Hop 4 shows 20 ms? (Same reason: slow-path ICMP generation on Hop 3's CPU, not transit forwarding delay.)
- **Common Trap:** Misreading intermediate ICMP rate-limiting in `mtr` as network packet loss.
</details>

<details>
<summary>136. [Intermediate] How do you diagnose a Path MTU black hole?</summary>

- **Concise Answer:** Symptom: `ping`, SSH handshake, and small requests work, but large HTTPS payloads, file uploads, or TLS certificates stall and time out. Confirm with `ping -M do -s 1472 <host>` (Linux) and binary-search down until it succeeds (e.g., `1372`). Fix by permitting ICMP Type 3 Code 4 (`Fragmentation Needed`) through firewalls and/or enabling **TCP MSS clamping** on VPN/PPPoE routers.
- **Go Deeper:** `1472 + 20 (IPv4) + 8 (ICMP) = 1500` bytes; if a VPN tunnel has 1400 MTU, `1472` fails while `1372` (`1400 B`) succeeds.
- **Likely Follow-Up:** Why do TLS handshakes sometimes stall on MTU black holes even when TCP 3-way handshake succeeds? (`SYN`/`SYN-ACK` are tiny ~60 B packets, while the server's `Certificate` flight is > 1,500 B!)
- **Common Trap:** Forgetting `-M do` on Linux (`-f` on Windows), which lets the local OS fragment the ping and hides the path limit.
</details>

<details>
<summary>137. [Intermediate] An API server has 15,000 sockets stuck in `CLOSE_WAIT` (`ss -s`). What is wrong, and how do you fix it?</summary>

- **Concise Answer:** `CLOSE_WAIT` means the remote client already sent `FIN` and the local kernel ACKed it, waiting for the *local application* to call `close()` on the socket. Thousands of `CLOSE_WAIT` sockets indicate an **application file-descriptor leak** (e.g., unclosed HTTP client responses or missing `finally`/`defer resp.Body.Close()`), not a kernel or network bug.
- **Go Deeper:** Eventually the process hits `ulimit -n` (`Too many open files`) and stops accepting new connections.
- **Likely Follow-Up:** Contrast `CLOSE_WAIT` with a spike in `TIME_WAIT`. (`TIME_WAIT` is normal on the *active closer* for 60s and clears automatically; `CLOSE_WAIT` never clears until the buggy process closes the fd or restarts.)
- **Common Trap:** Trying to tune `sysctl` TCP timeouts to "fix" `CLOSE_WAIT`—kernel tuning cannot close an application's leaked file descriptor.
</details>

<details>
<summary>138. [Intermediate] How do you design VLANs and Wi-Fi for a 200-person office?</summary>

- **Concise Answer:** Segment into **VLAN 10 (Corp)**, **VLAN 20 (VoIP with QoS)**, **VLAN 30 (Guest, Internet-only + client isolation)**, **VLAN 40 (IoT/Printers)**, and **VLAN 99 (Mgmt)**, sizing VLSM subnets largest-to-smallest. Connect PoE+ Access Switches via LACP trunks to an HA L3 Core Switch Stack (with SVIs + DHCP Relay), fronted by an HA Firewall + Dual ISPs. Deploy Wi-Fi 6 APs for capacity (~30 users/AP) using 5 GHz non-overlapping channels and 2.4 GHz (1, 6, 11) at moderate TX power.
- **Go Deeper:** Enforce `Guest -> RFC 1918` deny rules on the firewall and enable DHCP Snooping + DAI on switches.
- **Likely Follow-Up:** Why keep 2.4 GHz TX power lower than 5 GHz? (Because 2.4 GHz propagates farther, clients "stick" to 2.4 GHz instead of roaming to faster 5 GHz.)
- **Common Trap:** Assuming VLANs automatically block inter-VLAN routing without ACLs/firewall rules.
</details>

<details>
<summary>139. [Advanced] `tcpdump` on a Linux server shows incoming `SYN` packets, but no `SYN-ACK` is sent. List the top 3 causes.</summary>

- **Concise Answer:** (1) Host firewall (`iptables`/`nftables`) is dropping the `SYN` *after* `tcpdump`'s raw NIC ingress hook; (2) **Reverse Path Filtering (`rp_filter = 1`)** is dropping the packet due to asymmetric routing; (3) the kernel's Accept queue (`somaxconn`) is full with `tcp_abort_on_overflow` or `SYN` backlog exhaustion.
- **Go Deeper:** Check `iptables -L -v -n` (packet counters), `nstat -az TcpExt*`, and `sysctl net.ipv4.conf.all.rp_filter`.
- **Likely Follow-Up:** Where does `tcpdump` sit relative to `iptables` on outbound vs. inbound? (Inbound: `NIC -> tcpdump -> iptables`; Outbound: `iptables -> tcpdump -> NIC`.)
- **Common Trap:** Assuming a packet visible in `tcpdump` must have passed `iptables`.
</details>

<details>
<summary>140. [Advanced] Users report intermittent `502 Bad Gateway` errors from Nginx/ALB to an upstream Node/Go/Python service. What is the classic TCP cause?</summary>

- **Concise Answer:** A **keepalive timeout race condition**: the upstream application's HTTP keepalive timeout (e.g., Node.js default 5s, Go/Python defaults) is *shorter* than the reverse proxy's upstream connection pool idle timeout (e.g., 60s). When the upstream sends `FIN` at 5s right as the proxy sends a new HTTP request on that pooled socket, the upstream replies with `RST`, causing the proxy to return `502 Bad Gateway`.
- **Go Deeper:** Fix by setting the upstream server's keepalive/idle timeout **strictly greater** than the proxy/ALB's idle timeout (e.g., proxy 60s, upstream 65s).
- **Likely Follow-Up:** How do you confirm this in `tcpdump`? (Look for the proxy sending `PSH,ACK` HTTP request immediately followed by `RST` from the upstream, or crossing a `FIN` from upstream.)
- **Common Trap:** Blaming application crashes or raising proxy read timeouts (`504`) when the root cause is a `FIN`/`RST` keepalive race (`502`).
</details>

<details>
<summary>141. [Intermediate] How do you measure DNS, TCP, TLS, and TTFB latency from the command line?</summary>

- **Concise Answer:** Use `curl -w` format variables: `time_namelookup` (DNS), `time_connect` (TCP handshake complete), `time_appconnect` (TLS handshake complete), `time_starttransfer` (TTFB), and `time_total`. Subtracting consecutive values isolates exact phase durations (e.g., `time_appconnect - time_connect` = TLS handshake time).
- **Go Deeper:** Comparing `time_connect` (1 RTT) vs. `time_starttransfer - time_appconnect` (1 RTT + server think time) immediately separates network RTT from slow backend database queries.
- **Likely Follow-Up:** What does `curl -v` show that `curl -w` doesn't? (Resolved IP, TLS version/cipher, X.509 cert subject/SAN/expiry, ALPN `h2`, and full HTTP request/response headers.)
- **Common Trap:** Confusing `time_starttransfer` (cumulative from $t=0$) with isolated server processing time.
</details>

<details>
<summary>142. [Intermediate] A container inside Kubernetes cannot resolve external DNS (`api.github.com`), but can curl an external IP. How do you debug?</summary>

- **Concise Answer:** Check `/etc/resolv.conf` inside the pod (should point to `kube-dns` / CoreDNS ClusterIP, e.g., `10.96.0.10`), test `dig @10.96.0.10 api.github.com` to verify CoreDNS pods and kube-proxy UDP/TCP 53 routing, and check CoreDNS logs + NetworkPolicies (egress UDP/53 allowed) + upstream node `/etc/resolv.conf`.
- **Go Deeper:** Also check **`ndots:5`** in `/etc/resolv.conf`—Kubernetes pods try 4–5 search-domain suffixes (`svc.cluster.local`, `cluster.local`, etc.) before querying the external domain, multiplying DNS queries by 5–10× and sometimes hitting DNS rate limits or `conntrack` table exhaustion!
- **Likely Follow-Up:** How do you avoid `ndots:5` amplification for external domains? (Use a trailing dot like `api.github.com.` or set `dnsConfig: options: [{name: ndots, value: "2"}]`.)
- **Common Trap:** Overlooking `ndots:5` search-path amplification when debugging intermittent Kubernetes DNS timeouts.
</details>

<details>
<summary>143. [Advanced] Why does `conntrack` table exhaustion happen on Linux NAT/Kubernetes nodes, and what are the symptoms?</summary>

- **Concise Answer:** Linux Netfilter tracks stateful NAT and firewall connections in `nf_conntrack` (fixed max size `nf_conntrack_max`, e.g., 65K–262K entries). Under high short-lived connection churn (like DNS UDP queries or microservices without keepalive), the table fills up and the kernel silently drops new `SYN` or UDP packets—logging `nf_conntrack: table full, dropping packet` in `dmesg`.
- **Go Deeper:** Fix by enabling HTTP/2 or connection pooling, using `NOTRACK` (`raw` table) for stateless high-volume traffic, or raising `nf_conntrack_max` + hashsize.
- **Likely Follow-Up:** Why do UDP DNS queries linger in `conntrack`? (Because UDP is connectionless, `conntrack` holds entries for 30–180s waiting for replies.)
- **Common Trap:** Looking only at CPU/RAM (both look normal!) while `nf_conntrack` silently drops packets.
</details>

<details>
<summary>144. [Intermediate] What happens if a switch port has a duplex mismatch (1000-Full vs. 100-Half)?</summary>

- **Concise Answer:** The half-duplex side runs CSMA/CD and expects only one side to transmit at a time, while the full-duplex side transmits whenever it wants. The half-duplex side sees constant **late collisions** and backs off, while the full-duplex side sees **FCS/CRC errors and runts**—resulting in brutal 1–5% throughput even though the link shows "UP".
- **Go Deeper:** Always leave **Auto-Negotiation** enabled on both sides (mandatory for 1000BASE-T Gigabit Ethernet); forcing one side to Full while leaving the other on Auto causes the Auto side to fall back to Half-duplex!
- **Likely Follow-Up:** Which interface counters (`ip -s link` / `ethtool -S`) reveal a duplex mismatch? (Late collisions on the half-duplex side; CRC/alignment errors on the full-duplex side.)
- **Common Trap:** Manually hardcoding `100/Full` on one switch port without hardcoding the peer.
</details>

<details>
<summary>145. [Basic] What is `127.0.0.1` vs. `0.0.0.0` when binding a server socket?</summary>

- **Concise Answer:** Binding to `127.0.0.1:8080` restricts the socket to the local loopback interface—only processes on the *same machine* can connect. Binding to `0.0.0.0:8080` (wildcard `INADDR_ANY`) listens on *all* IPv4 interfaces on the machine (loopback, LAN NIC, VPN NIC), allowing remote clients to connect.
- **Go Deeper:** For IPv6 dual-stack, binding `::` typically accepts both IPv6 and IPv4-mapped (`::ffff:x.x.x.x`) connections unless `IPV6_V6ONLY` is set.
- **Likely Follow-Up:** What does `0.0.0.0/0` mean in a routing table vs. `0.0.0.0` in `ss -tulnp`? (In a routing table, it's the default route matching any destination; in `ss`, it means "listen on all local IPv4 addresses.")
- **Common Trap:** Running a dev server bound to `127.0.0.1` inside a Docker container and wondering why `docker run -p 8080:8080` returns `Connection reset/refused` from the host.
</details>

<details>
<summary>146. [Intermediate] Explain what happens if a server's `somaxconn` / Accept queue overflows.</summary>

- **Concise Answer:** Once the 3-way handshake finishes, the kernel moves the socket from the SYN queue to the **Accept queue** (capped by `min(backlog, net.core.somaxconn)`). If the application (e.g., single-threaded worker or GC pause) doesn't call `accept()` fast enough, the Accept queue fills: by default Linux silently drops incoming final `ACK`s (making the client retry, or sending `RST` if `tcp_abort_on_overflow=1`), causing tail latency spikes and failed connections.
- **Go Deeper:** Monitor with `ss -lnt` (`Recv-Q` = current queued, `Send-Q` = max backlog) and `nstat -az TcpExtListenOverflows`.
- **Likely Follow-Up:** Does raising `somaxconn` alone fix a slow application? (No—it only absorbs short bursts; sustained overload requires faster `accept()` / more worker threads.)
- **Common Trap:** Tuning `tcp_max_syn_backlog` when the bottleneck is actually the Accept queue (`somaxconn`).
</details>

<details>
<summary>147. [Advanced] Why can't you just use `ping` to check if a web server is healthy in a load balancer health check?</summary>

- **Concise Answer:** ICMP `ping` only tests that the host's kernel L3 stack is alive—it succeeds even if Nginx crashed, the app deadlocked, the disk is full, or the database connection pool is exhausted. Production load balancers use **L7 HTTP health checks** (e.g., `GET /healthz` returning `200 OK`) verifying the app process and critical dependencies.
- **Go Deeper:** Keep `/healthz` lightweight (avoid expensive DB writes) and separate **liveness** (is the process alive?) from **readiness** (should the LB send traffic?).
- **Likely Follow-Up:** What happens if `/healthz` checks an external downstream dependency that flickers? (Every backend fails health checks simultaneously, causing a cascading outage!)
- **Common Trap:** Making `/healthz` query 5 external APIs and taking down the whole cluster when one non-critical API blips.
</details>

<details>
<summary>148. [Intermediate] How does Split-Horizon DNS work in corporate/cloud environments?</summary>

- **Concise Answer:** Split-Horizon (Split-Brain) DNS returns *different* IP addresses for the same domain name depending on who asks. External Internet users resolving `api.company.com` get the public CDN/ALB IP, while internal employees on the corporate VPN/VPC get the private RFC 1918 IP (`10.20.1.50`), keeping internal traffic off the public Internet.
- **Go Deeper:** Implemented via AWS Route 53 Private Hosted Zones or internal BIND/CoreDNS views.
- **Likely Follow-Up:** What breaks if a developer uses hardcoded `1.1.1.1` DoH in their browser while on the corporate VPN? (The browser bypasses the internal DNS server and gets the public IP or `NXDOMAIN` for `.internal` domains.)
- **Common Trap:** Forgetting to update both public and private DNS zones during a migration.
</details>

<details>
<summary>149. [Advanced] Explain how `traceroute` differs on Linux (UDP/ICMP) vs. Windows (`tracert` ICMP) vs. `tcptraceroute`.</summary>

- **Concise Answer:** Classic Linux `traceroute` sends **UDP** packets to high ports (`33434+`), expecting `ICMP Time Exceeded` from routers and `ICMP Port Unreachable` from the destination. Windows `tracert` uses **ICMP Echo Request** (`ping` probes with incrementing TTL). **`tcptraceroute`** sends **TCP `SYN`** packets to port 80/443, bypassing firewalls that block UDP/ICMP probes.
- **Go Deeper:** Using `traceroute -T -p 443 <host>` on Linux lets you trace the *exact* path your HTTPS traffic takes through stateful firewalls.
- **Likely Follow-Up:** Why might UDP `traceroute` show `* * *` at the final destination even when the server is up? (Firewalls silently drop UDP port 33434 without sending `ICMP Port Unreachable`.)
- **Common Trap:** Concluding a web server is unreachable because default UDP `traceroute` timed out at the perimeter firewall.
</details>

<details>
<summary>150. [Basic] What is the difference between a private IP, a public IP, and an Elastic/Static IP in cloud/home networks?</summary>

- **Concise Answer:** A **private IP** (RFC 1918, e.g., `192.168.1.5`) is only routable inside a LAN/VPC and is not globally unique. A **public IP** is globally unique and routable on the Internet. An **Elastic/Static IP** is a public IP permanently reserved to your account so it survives instance/router reboots, whereas ephemeral public IPs change on stop/start.
- **Go Deeper:** Even when an instance has a public/Elastic IP in a VPC, the OS inside the VM only sees its private IP; the Internet Gateway performs 1:1 NAT.
- **Likely Follow-Up:** Why shouldn't you hardcode Elastic IPs in client apps instead of using DNS? (Hardcoded IPs break multi-region failover, CDN routing, and blue-green replacements.)
- **Common Trap:** Looking for the cloud public IP inside `ip addr` on an EC2 instance and thinking it's missing.
</details>

---

### Topic 9: Numerical & Calculation Drills (Q151–Q160)

<details>
<summary>151. [Basic] Calculate total delay (transmission + propagation) to send a 1,500-byte packet over a 100 Mbps link of length 2,000 km ($s = 2 \times 10^8\text{ m/s}$).</summary>

- **Concise Answer:**
  - Transmission delay: $d_{\text{trans}} = \frac{1500 \times 8\text{ bits}}{100 \times 10^6\text{ bps}} = \frac{12,000}{10^8} = \mathbf{0.12\text{ ms}}$.
  - Propagation delay: $d_{\text{prop}} = \frac{2,000 \times 10^3\text{ m}}{2 \times 10^8\text{ m/s}} = \mathbf{10\text{ ms}}$.
  - Total delay = $0.12 + 10 = \mathbf{10.12\text{ ms}}$.
- **Go Deeper:** Notice propagation dominates by > 80× on a long-haul link, whereas transmission dominates on a 10-meter LAN.
- **Likely Follow-Up:** What if the packet size doubles to 3,000 bytes? ($d_{\text{trans}}$ doubles to 0.24 ms; $d_{\text{prop}}$ stays 10 ms -> 10.24 ms.)
- **Common Trap:** Forgetting to multiply bytes by 8 to get bits.
</details>

<details>
<summary>152. [Basic] Find the network address, broadcast address, and usable host count for `10.50.100.200/21`.</summary>

- **Concise Answer:** `/21` leaves $32 - 21 = 11$ host bits ($2^{11} - 2 = \mathbf{2,046\text{ usable hosts}}$). Mask = `255.255.248.0`, block size in 3rd octet = $256 - 248 = 8$ (`96, 104, ...`). `100` falls in `96` (`96` to `103`). Network = **`10.50.96.0`**, Broadcast = **`10.50.103.255`**.
- **Go Deeper:** Usable range is `10.50.96.1` through `10.50.103.254` (including `10.50.96.255` and `10.50.97.0`, which ARE valid host IPs inside a `/21`!).
- **Likely Follow-Up:** Is `10.50.97.0` a valid host IP in this `/21`? (Yes! Only `10.50.96.0` and `10.50.103.255` are reserved.)
- **Common Trap:** Treating `.0` or `.255` in intermediate `/24` boundaries as invalid inside a `/21` supernet.
</details>

<details>
<summary>153. [Intermediate] Summarize these 4 contiguous subnets into one CIDR supernet: `192.168.16.0/24`, `192.168.17.0/24`, `192.168.18.0/24`, `192.168.19.0/24`.</summary>

- **Concise Answer:** 4 contiguous `/24`s = $4 \times 256 = 1,024$ IPs = `/22`. Check alignment: in binary, `16 = 00010000`, `17 = 00010001`, `18 = 00010010`, `19 = 00010011`. The first 6 bits of the 3rd octet (`000100`) are identical ($16 + 6 = 22$). Summary route = **`192.168.16.0/22`**.
- **Go Deeper:** Notice `192.168.17.0/24`–`192.168.20.0/24` could *not* be summarized into a single `/22` because `17` is not divisible by 4!
- **Likely Follow-Up:** What is the subnet mask of `/22`? (`255.255.252.0`.)
- **Common Trap:** Summarizing 4 `/24`s that don't start on a multiple-of-4 boundary.
</details>

<details>
<summary>154. [Intermediate] A 10 Gbps link has an RTT of 40 ms. What minimum TCP Receive Window (in MB) is needed to achieve 100% link utilization?</summary>

- **Concise Answer:** Required window = $\text{BDP} = R \times \text{RTT} = (10 \times 10^9\text{ bps}) \times 0.04\text{ s} = 4 \times 10^8\text{ bits}$. Divide by 8: $\frac{4 \times 10^8}{8} = 50,000,000\text{ bytes} = \mathbf{50\text{ MB}}$ ($\approx 47.68\text{ MiB}$).
- **Go Deeper:** With a default 64 KB window (without Window Scaling), max throughput would be $\frac{65,535 \times 8}{0.04} \approx 13.1\text{ Mbps}$—just 0.13% of the 10 Gbps link!
- **Likely Follow-Up:** What Window Scale shift count is needed to advertise $\ge 50\text{ MB}$? ($65535 \times 2^{10} \approx 67.1\text{ MB}$, so shift count $\ge 10$.)
- **Common Trap:** Leaving BDP in bits instead of dividing by 8 for bytes/MB.
</details>

<details>
<summary>155. [Intermediate] Calculate Stop-and-Wait link utilization for 1,000-byte frames on a 10 Mbps link with 20 ms RTT (ignore ACK transmission time).</summary>

- **Concise Answer:**
  - $d_{\text{trans}} = \frac{1000 \times 8}{10 \times 10^6} = 0.8\text{ ms}$.
  - Total cycle time = $d_{\text{trans}} + \text{RTT} = 0.8 + 20 = 20.8\text{ ms}$.
  - Utilization $U = \frac{0.8}{20.8} \approx \mathbf{3.85\%}$ (effective throughput = $0.385\text{ Mbps}$).
- **Go Deeper:** To reach 100% utilization with sliding window, minimum window size $W = \lceil 20.8 / 0.8 \rceil = \mathbf{26\text{ frames}}$.
- **Likely Follow-Up:** What is $a = d_{\text{prop}} / d_{\text{trans}}$ here? ($d_{\text{prop}} = \text{RTT}/2 = 10\text{ ms}$, so $a = 10 / 0.8 = 12.5$, and $U = \frac{1}{1 + 2(12.5)} = \frac{1}{26} = 3.85\%$.)
- **Common Trap:** Using one-way propagation delay instead of RTT in the Stop-and-Wait denominator.
</details>

<details>
<summary>156. [Intermediate] Compute the CRC remainder for data `110101` with generator polynomial $G(x) = x^3 + x + 1$ (`1011`).</summary>

- **Concise Answer:** Append $r = 3$ zeros -> `110101000`. Perform modulo-2 XOR division by `1011`:
  - `1101 ^ 1011 = 0110` -> bring down `0` -> `1100 ^ 1011 = 0111` -> bring down `1` -> `1111 ^ 1011 = 0100` -> bring down `0` -> `1000 ^ 1011 = 0011` -> bring down `00` -> `110` (3 bits, can't divide by 4-bit `1011`? Wait: let's trace carefully bit by bit!).
  - Step trace on `110101000` (9 bits):
    1. `1101 ^ 1011 = 0110` (rem `110`, next bit `0` -> `1100`)
    2. `1100 ^ 1011 = 0111` (rem `111`, next bit `1` -> `1111`)
    3. `1111 ^ 1011 = 0100` (rem `100`, next bit `0` -> `1000`)
    4. `1000 ^ 1011 = 0011` (rem `011`, next bit `0` -> `0110`)
    5. `0110` (leading 0, shift) -> `1100 ^ 1011 = 0111`? Wait: `110101000` has 9 bits: indices 0..3=`1101`, 4=`0`, 5=`1`, 6=`0`, 7=`0`, 8=`0`.
       - Step 1 (0..3): `1101 ^ 1011 = 0110`
       - Bring bit 4 (`0`): `1100 ^ 1011 = 0111`
       - Bring bit 5 (`1`): `1111 ^ 1011 = 0100`
       - Bring bit 6 (`0`): `1000 ^ 1011 = 0011`
       - Bring bit 7 (`0`): `0110` (leading `0`, quotient bit 0)
       - Bring bit 8 (`0`): `1100 ^ 1011 = 0111`
  - Final 3-bit CRC remainder = **`111`**. Transmitted frame = **`110101111`**.
- **Go Deeper:** The receiver divides `110101111` by `1011` and checks that the remainder is `000`.
- **Likely Follow-Up:** Why do we append $r$ zeros where $r = \text{degree}(G)$? (So the remainder is guaranteed to have at most $r$ bits.)
- **Common Trap:** Using normal binary subtraction with borrowing instead of XOR (modulo-2) subtraction.
</details>

<details>
<summary>157. [Intermediate] Calculate Shannon's maximum channel capacity for a 1 MHz channel with $\text{SNR} = 20\text{ dB}$.</summary>

- **Concise Answer:** Convert $\text{SNR}_{\text{dB}} = 20\text{ dB}$ to linear ratio: $\text{SNR} = 10^{20/10} = 100$. Apply Shannon's formula:
  $$C = 10^6 \times \log_2(1 + 100) = 10^6 \times \log_2(101) \approx 10^6 \times 6.658 = \mathbf{6.658\text{ Mbps}}$$
- **Go Deeper:** Notice doubling bandwidth doubles capacity linearly, whereas doubling SNR only increases capacity logarithmically.
- **Likely Follow-Up:** What if $\text{SNR} = 30\text{ dB}$? ($\text{SNR} = 1000$, $\log_2(1001) \approx 9.97 \rightarrow \mathbf{9.97\text{ Mbps}}$.)
- **Common Trap:** Plugging `20` directly into $\log_2(1 + 20) = 4.39\text{ Mbps}$.
</details>

<details>
<summary>158. [Intermediate] A 4,000-byte IPv4 payload (total packet 4,020 bytes, `DF=0`) hits a link with MTU = 1,500 bytes. Compute the payload size, `MF`, and `Offset` of each fragment.</summary>

- **Concise Answer:** Max payload per fragment $\le 1500 - 20 = 1480$, and 1480 is divisible by 8 ($1480 / 8 = 185$).
  - **Fragment 1:** 1,480 B payload (1,500 B total), `MF = 1`, `Offset = 0`.
  - **Fragment 2:** 1,480 B payload (1,500 B total), `MF = 1`, `Offset = 185`.
  - **Fragment 3:** $4000 - 2960 = \mathbf{1,040\text{ B}}$ payload (1,060 B total), `MF = 0`, `Offset = 370` ($2960 / 8$).
- **Go Deeper:** Total bytes sent across the wire = $1500 + 1500 + 1060 = 4,060$ bytes (40 extra bytes from 2 extra IPv4 headers).
- **Likely Follow-Up:** What if `DF = 1` was set? (Router drops the packet and sends ICMP `Fragmentation Needed`, Type 3 Code 4.)
- **Common Trap:** Including the 20-byte IP header when computing `Fragment Offset` (Offset only counts *payload* bytes / 8).
</details>

<details>
<summary>159. [Advanced] An HTTP/2 page has 100 small 2 KB assets, RTT = 50 ms, TLS 1.3 + TCP = 2 RTT, and negligible transmission time. Compare cold load time for HTTP/1.1 (6 connections) vs. HTTP/2 (1 connection) vs. HTTP/3 (1 connection).</summary>

- **Concise Answer:**
  - **HTTP/1.1 (6 parallel TCP+TLS connections, no pipelining):** Handshake = 2 RTT (100 ms). 100 assets over 6 connections = $\lceil 100 / 6 \rceil = 17$ sequential request batches × 1 RTT = 850 ms. Total $\approx \mathbf{950\text{ ms}}$.
  - **HTTP/2 (1 connection, multiplexed):** Handshake = 2 RTT (100 ms). All 100 assets requested concurrently in 1 RTT (50 ms) (assuming `initcwnd` / flow control allows, or ~2–3 RTT with slow start). Best-case $\approx \mathbf{150\text{–}250\text{ ms}}$.
  - **HTTP/3 (QUIC 1-RTT handshake):** Handshake = 1 RTT (50 ms) + 1–2 RTT data $\approx \mathbf{100\text{–}150\text{ ms}}$.
- **Go Deeper:** In practice, TCP Slow Start (`initcwnd = 10` MSS $\approx 14.6$ KB) means sending 200 KB requires ~4 RTTs of congestion-window doubling ($14.6 \to 29.2 \to 58.4 \to 116.8 \to 233.6$ KB).
- **Likely Follow-Up:** What happens to HTTP/2 if 1% packet loss occurs? (TCP HoL blocking stalls *all* 100 multiplexed streams briefly; HTTP/3 only stalls the affected stream(s).)
- **Common Trap:** Forgetting TCP Slow Start when estimating multi-hundred-KB transfers.
</details>

<details>
<summary>160. [Advanced] Encode the 4-bit dataword `1011` using even-parity Hamming(7,4), and then locate/correct a single-bit error if received as `1010101`.</summary>

- **Concise Answer:**
  1. **Encode `1011`** (data bits at positions 3, 5, 6, 7 -> $d_3=1, d_5=0, d_6=1, d_7=1$):
     - $p_1$ (covers 1, 3, 5, 7): $p_1 \oplus 1 \oplus 0 \oplus 1 = 0 \implies p_1 = \mathbf{0}$.
     - $p_2$ (covers 2, 3, 6, 7): $p_2 \oplus 1 \oplus 1 \oplus 1 = 0 \implies p_2 = \mathbf{1}$.
     - $p_4$ (covers 4, 5, 6, 7): $p_4 \oplus 0 \oplus 1 \oplus 1 = 0 \implies p_4 = \mathbf{0}$.
     - Valid 7-bit codeword (positions 1..7) = **`0110011`**.
  2. **Decode received `1010101`** (positions 1..7: `1, 0, 1, 0, 1, 0, 1`):
     - $c_1$ (1, 3, 5, 7): $1 \oplus 1 \oplus 1 \oplus 1 = \mathbf{0}$.
     - $c_2$ (2, 3, 6, 7): $0 \oplus 1 \oplus 0 \oplus 1 = \mathbf{0}$.
     - $c_4$ (4, 5, 6, 7): $0 \oplus 1 \oplus 0 \oplus 1 = \mathbf{0}$ (Wait: `1010101` has 0 errors! Let's test `1011101`—flipped bit 4—instead: $c_1 = 1\oplus 1\oplus 1\oplus 1 = 0$, $c_2 = 0\oplus 1\oplus 0\oplus 1 = 0$, $c_4 = 1\oplus 1\oplus 0\oplus 1 = 1 \implies \text{syndrome } 100_2 = \mathbf{4}$, flip position 4!).
     - For `1010101`, syndrome $c_4 c_2 c_1 = 000_2 = 0$ (no error; dataword = `1101`).
- **Go Deeper:** Notice how the 3-bit syndrome $(c_4 c_2 c_1)_2$ directly outputs the 1-based binary index of the corrupted bit!
- **Likely Follow-Up:** What happens if *two* bits flip in Hamming(7,4)? (Standard Hamming(7,4) miscorrects a third bit; adding an 8th overall parity bit enables SECDED to detect 2-bit errors safely.)
- **Common Trap:** Mixing up 1-based bit positions (`1..7`) with 0-based array indices (`0..6`).
</details>

---
**Navigation:** [Module Index](./README.md) | [Previous Module: Scenarios](../07-scenarios/README.md) | [Next Module: Cheatsheets](../09-cheatsheets/README.md)
