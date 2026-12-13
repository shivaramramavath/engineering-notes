# IoT Protocols Overview (MQTT and CoAP)

> **Summary:** IoT application protocols like MQTT (publish-subscribe over TCP) and CoAP (RESTful request-response over UDP) minimize header overhead, battery usage, and bandwidth consumption for constrained sensors and unreliable networks.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [Transport Layer](../03-transport-layer/README.md), [Application Layer](../04-application-layer/README.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 15–20 min |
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
- **MQTT (Message Queuing Telemetry Transport):** A lightweight, binary **publish-subscribe** messaging protocol running over **TCP** (port 1883, or 8883 with TLS) with a minimal 2-byte fixed header, designed for one-to-many telemetry and unreliable links.
- **CoAP (Constrained Application Protocol, RFC 7252):** A lightweight binary **request-response** protocol running over **UDP** (port 5683, or 5684 with DTLS) with a 4-byte fixed header, bringing HTTP-like REST semantics (`GET`, `POST`, `PUT`, `DELETE`) to constrained microcontrollers.

---

## 2. Why It Exists
Standard web protocols like HTTP/1.1 over TCP are poorly suited for battery-powered IoT sensors (e.g., soil moisture sensors, smart meters, wearables) for three reasons:
1. **Verbose text headers:** HTTP/1.1 headers often consume hundreds of bytes to send a 4-byte temperature reading.
2. **Memory and CPU constraints:** Microcontrollers with 32 KB of RAM cannot easily parse verbose text/JSON headers or maintain heavy connection pools.
3. **Power & intermittent connectivity:** Keeping radios awake for long TCP/TLS handshakes and polling drains batteries; constrained lossy links (LPWAN, Zigbee/6LoWPAN) need compact binary framing and sleep-friendly semantics.

---

## 3. Intuition & Analogy
- **MQTT** is like a **radio station / newsletter**: sensors publish readings to a topic (e.g., `factory/floor1/temp`) at a central post office (**Broker**), and any number of dashboards or alert systems subscribe to that topic without the sensor ever knowing who is listening.
- **CoAP** is like sending **numbered postcards** (UDP datagrams) with a tiny 4-byte stamp: if a postcard is marked "Confirmable," the receiver sends a tiny receipt; otherwise, it is fire-and-forget, saving battery and airtime.

---

## 4. How It Works

### MQTT Publish-Subscribe & QoS Levels
Clients connect to a central **MQTT Broker** over TCP/TLS. Publishers send messages to hierarchical **Topics** (supporting wildcards `+` for single level, `#` for multi-level).
- **QoS 0 (At most once):** Fire-and-forget; no MQTT-level ACK.
- **QoS 1 (At least once):** `PUBLISH` -> `PUBACK`; retried until acknowledged (duplicates possible).
- **QoS 2 (Exactly once):** 4-step handshake (`PUBLISH` -> `PUBREC` -> `PUBREL` -> `PUBCOMP`); highest overhead, zero duplicates.

```mermaid
sequenceDiagram
    participant Sensor as "Sensor (Publisher)"
    participant Broker as "MQTT Broker"
    participant Dash as "Dashboard (Subscriber)"
    Dash->>Broker: "SUBSCRIBE (factory/+/temp)"
    Sensor->>Broker: "PUBLISH (factory/1/temp = 24C, QoS 1)"
    Broker-->>Sensor: "PUBACK"
    Broker->>Dash: "PUBLISH (factory/1/temp = 24C)"
```

### CoAP over UDP (RFC 7252)
CoAP uses a **4-byte binary header** and supports 4 message types:
1. **CON (Confirmable):** Reliable delivery over UDP via exponential-backoff retransmissions until an **ACK** arrives.
2. **NON (Non-confirmable):** Unreliable fire-and-forget (e.g., frequent sensor readings where losing one is fine).
3. **ACK (Acknowledgement)** and **RST (Reset)**.
CoAP also supports **Observe** (RFC 7641) so a client can subscribe to resource changes without polling, and maps cleanly to HTTP via CoAP-HTTP proxies.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **MQTT Broker** | Central server that receives all published messages, filters them by topic, and fans them out to matching subscribers. |
| **MQTT QoS (0, 1, 2)** | Delivery guarantee levels between client and broker: 0 (at most once), 1 (at least once), 2 (exactly once). |
| **Last Will and Testament (LWT)** | Pre-registered MQTT message the broker automatically publishes if a client disconnects ungracefully. |
| **Retained Message** | An MQTT message stored by the broker for a topic and immediately delivered to any new subscriber. |
| **CoAP CON / NON** | Confirmable (retransmitted until ACK) vs. Non-confirmable (fire-and-forget) UDP message types in CoAP. |
| **DTLS** | Datagram Transport Layer Security; provides TLS-equivalent encryption and authentication over UDP for CoAP. |
| **6LoWPAN** | IPv6 over Low-Power Wireless Personal Area Networks (IEEE 802.15.4); compresses IPv6 headers so CoAP/UDP fits in tiny 127-byte frames. |

---

## 6. Worked Example / Numerical

**Problem:** A temperature sensor sends a 4-byte payload (`24.5`) every minute over a low-power link. Compare application-layer + transport-layer header overhead for:
1. **HTTP/1.1 over TCP** (assume 200-byte HTTP request header + 20-byte TCP header + 20-byte IPv4 header)
2. **MQTT over TCP** (assume 2-byte fixed header + 12-byte topic/variable header + 20-byte TCP + 20-byte IPv4)
3. **CoAP over UDP** (assume 4-byte CoAP header + 6-byte URI-Path option + 8-byte UDP + 20-byte IPv4)

**Solution:**
1. **HTTP/1.1:** $200 + 20 + 20 + 4 = \mathbf{244\text{ bytes}}$ (payload efficiency = $4/244 \approx 1.6\%$, plus 3-way TCP handshake if not persistent).
2. **MQTT:** $2 + 12 + 20 + 20 + 4 = \mathbf{58\text{ bytes}}$ (plus persistent TCP session keeps connection alive with tiny 2-byte `PINGREQ`/`PINGRESP`).
3. **CoAP:** $4 + 6 + 8 + 20 + 4 = \mathbf{42\text{ bytes}}$ (zero TCP handshake; stateless sleeping sensors can wake up, send one 42-byte UDP packet, and immediately return to deep sleep).

---

## 7. Advantages, Disadvantages & Trade-Offs

| Protocol | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **MQTT** | Decouples publishers and subscribers; built-in QoS 0/1/2, LWT, and retained messages; works well behind NAT/firewalls (outbound TCP to broker). | Requires always-on central Broker (scaling/HA needed); TCP overhead and keepalive traffic can drain ultra-constrained sleeping devices. |
| **CoAP** | Tiny 4-byte header over UDP; no TCP handshake (ideal for sleepy sensors); native REST (`GET`/`PUT`) maps easily to HTTP. | UDP has weaker NAT traversal and firewall friendliness than outbound TCP; no built-in broker fan-out (point-to-point unless paired with resource directory). |

---

## 8. Comparison Table

| Feature | MQTT | CoAP | HTTP/1.1 |
| :--- | :--- | :--- | :--- |
| **Architecture** | Publish / Subscribe (Brokered) | Request / Response (REST) | Request / Response (REST) |
| **Transport** | TCP (1883 / 8883 TLS) | UDP (5683 / 5684 DTLS) | TCP (80 / 443 TLS) |
| **Min Header Size** | 2 bytes | 4 bytes | Hundreds of bytes (text) |
| **Reliability** | TCP + QoS 0, 1, 2 | Optional (CON vs. NON) | TCP |
| **Power / Sleep** | Moderate (long-lived TCP) | Very high efficiency (UDP) | Low (unless HTTP/2+ persistent) |
| **Best Fit** | Telemetry fan-out, mobile/cloud IoT | Ultra-constrained sensors, 6LoWPAN | Web APIs, non-constrained gateways |

---

## 9. Real-World Usage
- **Smart Home & Industrial Telemetry:** MQTT connects millions of smart plugs, thermostats, and factory PLC gateways to cloud IoT platforms (AWS IoT Core, Azure IoT Hub, HiveMQ, EMQX).
- **Smart Metering & Streetlights:** CoAP (often with LwM2M — Lightweight M2M) manages battery-powered water/gas meters over NB-IoT and 6LoWPAN mesh networks.
- **Mobile Push / Chat:** Facebook Messenger historically adopted MQTT over TCP for mobile notifications due to its low battery and bandwidth overhead on flaky cellular links.

---

## 10. Common Misconceptions
1. **"MQTT QoS 2 guarantees end-to-end exactly-once delivery to subscribers."** False. MQTT QoS is defined *per hop* (Publisher -> Broker, and Broker -> Subscriber). If a subscriber is offline or crashes before persisting, or if the publisher sends at QoS 2 while the subscriber subscribes at QoS 0, end-to-end guarantees drop to the minimum.
2. **"CoAP is unreliable because it uses UDP."** False. CoAP's **CON (Confirmable)** messages implement lightweight application-layer ACKs and exponential-backoff retransmissions on top of UDP.
3. **"HTTP is never used in IoT."** False. Edge gateways and wall-powered devices (smart TVs, cameras) routinely use HTTPS/REST or gRPC; MQTT/CoAP shine specifically on constrained devices or massive fan-out telemetry.

---

## 11. Quick Revision
- **MQTT** = binary **pub-sub** over **TCP** (2-byte min header), using a central **Broker** and **Topics** (`+`, `#` wildcards).
- **MQTT QoS:** 0 (at most once), 1 (at least once), 2 (exactly once via 4-way handshake).
- **LWT (Last Will and Testament)** notifies subscribers if a client drops unexpectedly; **Retained** messages give new subscribers the latest state immediately.
- **CoAP** = binary **REST** (`GET`/`POST`/`PUT`/`DELETE`) over **UDP** (4-byte min header), secured by **DTLS**.
- **CoAP CON** = reliable via app-level ACK; **NON** = fire-and-forget.
- **1-Minute Spoken Interview Answer:** "MQTT and CoAP are lightweight binary protocols built for constrained IoT devices and lossy networks where HTTP's verbose text headers and connection overhead waste battery and bandwidth. MQTT is a publish-subscribe protocol over TCP with a 2-byte minimum header: sensors publish to topics on a central broker, which fans messages out to subscribers and supports three QoS levels, Last Will and Testament, and retained messages. CoAP is a RESTful request-response protocol over UDP with a 4-byte header, secured by DTLS. Because CoAP avoids TCP handshakes and offers Confirmable or Non-confirmable messages, it's ideal for ultra-low-power sleeping sensors, whereas MQTT excels at cloud telemetry and one-to-many fan-out."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] When would you choose MQTT over CoAP, and vice versa?</summary>

- **Concise Answer (2–5 sentences):** Choose **MQTT** when you need one-to-many pub-sub fan-out, persistent cloud connectivity behind NAT/firewalls (outbound TCP), or strict delivery semantics (QoS 1/2). Choose **CoAP** for ultra-constrained, battery-powered devices (e.g., sleeping sensors on 6LoWPAN/NB-IoT) that wake up briefly to send a single UDP packet and need RESTful device management without TCP handshake overhead.
- **Go Deeper:** MQTT also has **MQTT-SN** (MQTT for Sensor Networks) specifically adapted for UDP/Zigbee networks when a gateway translates to standard MQTT.
- **Likely Follow-Up:** Which one traverses home/enterprise NATs more easily? (MQTT, because it opens an outbound TCP connection to the broker; CoAP over UDP faces aggressive NAT timeout limits.)
- **Common Trap:** Saying CoAP is pub-sub; CoAP is natively request-response (though its `Observe` option mimics subscription).
</details>

<details>
<summary>2. [Basic] Explain MQTT QoS 0, 1, and 2.</summary>

- **Concise Answer (2–5 sentences):** **QoS 0** (at most once) is fire-and-forget with no acknowledgement. **QoS 1** (at least once) requires a `PUBACK` and retries if none arrives, guaranteeing delivery but risking duplicates. **QoS 2** (exactly once) uses a four-step handshake (`PUBLISH`, `PUBREC`, `PUBREL`, `PUBCOMP`) so the message is processed exactly once without duplicates.
- **Go Deeper:** In practice, many high-scale IoT systems use QoS 1 with idempotent consumers (deduplicating via message ID/timestamp) rather than QoS 2, avoiding the 4-packet overhead.
- **Likely Follow-Up:** Does QoS 2 work end-to-end automatically? (No, QoS is negotiated separately on each leg: publisher-to-broker and broker-to-subscriber.)
- **Common Trap:** Assuming QoS 0 means "TCP won't retransmit"; TCP still retransmits segments while the connection is up, but if the TCP connection drops, MQTT won't persist or retry the message.
</details>

<details>
<summary>3. [Basic] What are MQTT's Last Will and Testament (LWT) and Retained Messages?</summary>

- **Concise Answer (2–5 sentences):** **LWT** is a message a client registers with the broker during `CONNECT`; if the client disconnects unexpectedly (e.g., power loss, missed keepalives), the broker automatically publishes the LWT to notify subscribers that the device is offline. A **Retained Message** is flagged so the broker stores the latest message on a topic and immediately sends it to any new subscriber.
- **Go Deeper:** Combining both—publishing `"online"` as retained on connect and `"offline"` as a retained LWT—gives dashboards instant accurate device presence.
- **Likely Follow-Up:** When is LWT *not* sent? (When the client sends a clean `DISCONNECT` packet before closing the socket.)
- **Common Trap:** Confusing Retained Messages (latest message per topic) with Persistent Sessions (queuing missed QoS 1/2 messages for an offline subscriber).
</details>

<details>
<summary>4. [Intermediate] How does CoAP achieve reliability over UDP?</summary>

- **Concise Answer (2–5 sentences):** CoAP defines **Confirmable (CON)** messages. When a sender transmits a CON message with a 16-bit Message ID, it starts a retransmission timer with exponential backoff and resends the packet until the receiver returns an **ACK** with the matching Message ID. Non-critical telemetry can use **NON (Non-confirmable)** messages to skip ACKs.
- **Go Deeper:** Receivers track recent Message IDs to deduplicate retransmitted CON packets, and can piggyback the response payload directly inside the `ACK` packet to save a round trip.
- **Likely Follow-Up:** Why not just use TCP instead of rebuilding reliability in CoAP? (TCP's 3-way handshake, congestion control state, and 20-byte header are too heavy for tiny sleeping microcontrollers on 127-byte 802.15.4 frames.)
- **Common Trap:** Thinking CON messages guarantee in-order delivery like TCP; CoAP only guarantees delivery of individual messages, not a byte stream.
</details>

<details>
<summary>5. [Intermediate] Explain MQTT topic wildcards (`+` and `#`).</summary>

- **Concise Answer (2–5 sentences):** MQTT topics are hierarchical strings separated by `/` (e.g., `building1/floor2/room5/temp`). The single-level wildcard `+` matches exactly one level (e.g., `building1/+/room5/temp`), while the multi-level wildcard `#` matches zero or more levels and must appear only at the end of a topic filter (e.g., `building1/floor2/#`).
- **Go Deeper:** Wildcards are only allowed in `SUBSCRIBE` filters, never when a client `PUBLISH`es a message.
- **Likely Follow-Up:** Is `#` at the root safe in production? (Subscribing to `#` receives every message on the broker, which can overwhelm a client unless restricted by ACLs.)
- **Common Trap:** Putting `#` in the middle of a topic like `building1/#/temp`—this is invalid in the MQTT specification.
</details>

<details>
<summary>6. [Intermediate] How are MQTT and CoAP secured?</summary>

- **Concise Answer (2–5 sentences):** MQTT runs over **TLS** (port 8883) for transport encryption and server/client authentication (often using mutual TLS with X.509 device certificates), plus username/password or JWTs in `CONNECT` and topic-level ACLs on the broker. CoAP runs over **DTLS** (port 5684) using certificates, Pre-Shared Keys (PSK), or Raw Public Keys (RPK) to minimize handshake bytes on constrained devices.
- **Go Deeper:** DTLS adds sequence numbers and explicit retransmission to TLS so handshakes work over unreliable UDP datagrams.
- **Likely Follow-Up:** Why do constrained IoT devices often prefer PSK or RPK over full X.509 certificate chains in DTLS? (Parsing full ASN.1 X.509 certificate chains consumes significant RAM and multiple packets.)
- **Common Trap:** Thinking MQTT or CoAP encrypt payloads by default; plain ports 1883 and 5683 send everything in cleartext.
</details>

<details>
<summary>7. [Advanced] What new features did MQTT 5.0 add over MQTT 3.1.1?</summary>

- **Concise Answer (2–5 sentences):** MQTT 5.0 added **Shared Subscriptions** (load-balancing messages across a group of backend worker subscribers), **Message Expiry Intervals**, **Topic Aliases** (replacing long topic strings with 2-byte integers to save bandwidth), **User Properties** (key-value metadata headers), and **Reason Codes** on all ACKs for better debugging.
- **Go Deeper:** Before MQTT 5.0 Shared Subscriptions, scaling a single backend consumer of a high-volume topic required proprietary broker extensions.
- **Likely Follow-Up:** How do Topic Aliases save bandwidth? (The client sends the full topic string once with an integer alias, then sends an empty topic string + the alias on subsequent publishes.)
- **Common Trap:** Assuming MQTT 5.0 changed the transport from TCP; it still runs over TCP (or WebSockets).
</details>

<details>
<summary>8. [Advanced] Why do CoAP and 6LoWPAN often appear together in IoT?</summary>

- **Concise Answer (2–5 sentences):** IEEE 802.15.4 wireless links (used by Zigbee/Thread) have a maximum physical frame size of just **127 bytes**, whereas a standard IPv6 header alone is 40 bytes. **6LoWPAN** compresses IPv6 + UDP headers down to a few bytes and handles fragmentation. **CoAP** fits neatly into the remaining payload space because of its 4-byte binary header, enabling end-to-end IPv6 REST on tiny mesh nodes.
- **Go Deeper:** Matter (the smart-home standard) builds on Thread (802.15.4 + 6LoWPAN) and Wi-Fi for unified local IPv6 device interoperability.
- **Likely Follow-Up:** Why not use IPv4 on 802.15.4? (6LoWPAN was specifically standardized for IPv6's vast address space and stateless address autoconfiguration.)
- **Common Trap:** Thinking 6LoWPAN is an application protocol; it is an adaptation layer between Data Link (802.15.4) and Network (IPv6).
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A fleet of 10,000 delivery trucks publishes GPS coordinates every 5 seconds to `fleet/<truck_id>/gps`, and 3 backend microservices need to process all coordinates in a load-balanced pool. Which MQTT 5.0 feature should the microservices use, and what topic filter?
- **Solution:** Use **Shared Subscriptions** with the topic filter `$share/workers/fleet/+/gps`. All 3 microservices join the `workers` share group, and the broker distributes each published coordinate to *one* worker in the group rather than duplicating it to all 3.

**Problem 2:** A CoAP client sends a `CON` `GET /temp` request with Message ID `0x1234`, and the server's response is lost once. What happens?
- **Solution:** The client's retransmission timer expires, so it resends the exact same `CON` `GET /temp` with Message ID `0x1234`. When the server receives it, it either returns the cached `ACK` (if it already processed `0x1234`) or processes it and replies with `ACK` (`0x1234`) + `2.05 Content`.

---

## 14. Further Reading
- [RFC 7252 — The Constrained Application Protocol (CoAP)](https://datatracker.ietf.org/doc/html/rfc7252)
- [OASIS MQTT Version 5.0 Specification](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
- [RFC 4944 / RFC 6282 — 6LoWPAN Header Compression](https://datatracker.ietf.org/doc/html/rfc6282)

---
**Navigation:** [Previous: Cloud Networking and VPC Concepts](./02-cloud-networking-vpc-concepts.md) | [Module Index](./README.md) | Next: —
