# Computer Networks Cheatsheets

> **Summary:** Quick-reference tables and formulas covering IPv4 CIDR/subnetting, well-known ports, L2/L3/L4 packet headers, HTTP status codes (RFC 9110), TCP flags and states (RFC 9293), and performance equations.

---

## 1. IPv4 CIDR & Subnetting Reference Table

| Prefix | Subnet Mask | Wildcard | Total IPs | Usable Hosts ($2^h - 2$) | AWS/Cloud Usable ($2^h - 5$) | Block Size (in target octet) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| `/32` | `255.255.255.255` | `0.0.0.0` | 1 | 1 (host route) | — | 1 |
| `/31` | `255.255.255.254` | `0.0.0.1` | 2 | 2 (RFC 3021 P2P) | — | 2 |
| `/30` | `255.255.255.252` | `0.0.0.3` | 4 | 2 | — | 4 |
| `/29` | `255.255.255.248` | `0.0.0.7` | 8 | 6 | 3 | 8 |
| `/28` | `255.255.255.240` | `0.0.0.15` | 16 | 14 | 11 | 16 |
| `/27` | `255.255.255.224` | `0.0.0.31` | 32 | 30 | 27 | 32 |
| `/26` | `255.255.255.192` | `0.0.0.63` | 64 | 62 | 59 | 64 |
| `/25` | `255.255.255.128` | `0.0.0.127` | 128 | 126 | 123 | 128 |
| `/24` | `255.255.255.0` | `0.0.0.255` | 256 | 254 | 251 | 1 (in 3rd octet) |
| `/23` | `255.255.254.0` | `0.0.1.255` | 512 | 510 | 507 | 2 (in 3rd octet) |
| `/22` | `255.255.252.0` | `0.0.3.255` | 1,024 | 1,022 | 1,019 | 4 (in 3rd octet) |
| `/21` | `255.255.248.0` | `0.0.7.255` | 2,048 | 2,046 | 2,043 | 8 (in 3rd octet) |
| `/20` | `255.255.240.0` | `0.0.15.255` | 4,096 | 4,094 | 4,091 | 16 (in 3rd octet) |
| `/16` | `255.255.0.0` | `0.0.255.255` | 65,536 | 65,534 | 65,531 | 1 (in 2nd octet) |
| `/8` | `255.0.0.0` | `0.255.255.255` | 16,777,216 | 16,777,214 | — | 1 (in 1st octet) |

### Special IPv4 Ranges
- **RFC 1918 Private:** `10.0.0.0/8`, `172.16.0.0/12` (`172.16.0.0`–`172.31.255.255`), `192.168.0.0/16`
- **CGNAT (RFC 6598):** `100.64.0.0/10`
- **Loopback:** `127.0.0.0/8` | **APIPA / Link-Local:** `169.254.0.0/16` (cloud metadata `169.254.169.254`)
- **Multicast:** `224.0.0.0/4` (`224.0.0.0`–`239.255.255.255`) | **Default Route:** `0.0.0.0/0`

---

## 2. Well-Known & Registered Ports

| Port | Transport | Protocol | Purpose |
| :---: | :---: | :--- | :--- |
| **20 / 21** | TCP | FTP | Data (20) & Control (21) |
| **22** | TCP | SSH / SFTP / SCP | Encrypted remote shell & file transfer |
| **23** | TCP | Telnet | Unencrypted remote terminal (deprecated) |
| **25** | TCP | SMTP | Server-to-server mail relay |
| **53** | UDP / TCP | DNS | Name resolution (TCP for zone transfers / >512 B) |
| **67 / 68** | UDP | DHCP | Server (67) / Client (68) IP lease assignment |
| **80** | TCP | HTTP | Unencrypted web traffic |
| **110 / 995** | TCP | POP3 / POP3S | Mail retrieval (downloads & deletes by default) |
| **123** | UDP | NTP | Network clock synchronization |
| **143 / 993** | TCP | IMAP / IMAPS | Synchronized mailbox access |
| **161 / 162** | UDP | SNMP / Trap | Network monitoring & alerts |
| **389 / 636** | TCP | LDAP / LDAPS | Directory services |
| **443** | TCP / UDP | HTTPS (TLS) / HTTP/3 (QUIC) | Encrypted web & API traffic |
| **445** | TCP | SMB | Windows file sharing |
| **587 / 465** | TCP | SMTP Submission / SMTPS | Authenticated client email submission |
| **853** | TCP | DoT | DNS over TLS |
| **1883 / 8883** | TCP | MQTT / MQTTS | IoT pub-sub telemetry |
| **3306 / 5432** | TCP | MySQL / PostgreSQL | Relational databases |
| **5683 / 5684** | UDP | CoAP / CoAPS (DTLS) | Constrained IoT REST |
| **6379** | TCP | Redis | In-memory key-value store |

---

## 3. Packet Header Fields (L2 / L3 / L4)

### Ethernet II Frame (Layer 2)
```text
+-------------------+-------------------+-----------+-----------------------+---------+
| Dst MAC (6 B)     | Src MAC (6 B)     | Type (2B) | Payload (46–1500 B)   | FCS (4B)|
+-------------------+-------------------+-----------+-----------------------+---------+
  (Optional 802.1Q VLAN Tag: 4 bytes inserted before EtherType: 0x8100 + 12-bit VID)
  Common EtherTypes: 0x0800 (IPv4), 0x0806 (ARP), 0x86DD (IPv6)
```

### IPv4 Header (Layer 3 — 20 Bytes min, up to 60 Bytes)
```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version|  IHL  |  DSCP/ECN     |          Total Length         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Identification        |Flags|      Fragment Offset    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Time to Live |    Protocol   |         Header Checksum       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       Source IP Address                       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Destination IP Address                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
- **Protocol Numbers:** `1` = ICMP, `6` = TCP, `17` = UDP, `47` = GRE, `50` = ESP (IPsec).
- **Flags:** Bit 0 = 0, Bit 1 = `DF` (Don't Fragment), Bit 2 = `MF` (More Fragments).
- **Fragment Offset:** Measured in **8-byte (64-bit) units**.

### UDP Header (Layer 4 — Fixed 8 Bytes)
```text
+-----------------------+-----------------------+
| Source Port (16 bits) | Dest Port (16 bits)   |
+-----------------------+-----------------------+
| Length (16 bits)      | Checksum (16 bits)    |
+-----------------------+-----------------------+
```

### TCP Header (Layer 4 — RFC 9293, 20 Bytes min)
```text
+-----------------------+-----------------------+
| Source Port (16 bits) | Dest Port (16 bits)   |
+-----------------------+-----------------------+
|             Sequence Number (32 bits)         |
+-----------------------------------------------+
|          Acknowledgement Number (32 bits)     |
+-------+-------+-------+-----------------------+
|DataOff| Rsrvd | Flags |   Window Size (16b)   |
+-------+-------+-------+-----------------------+
| Checksum (16 bits)    | Urgent Pointer (16 b) |
+-----------------------+-----------------------+
```

---

## 4. TCP Flags & State Machine (RFC 9293)

### TCP Control Flags
| Flag | Meaning |
| :--- | :--- |
| **SYN** | Synchronize sequence numbers (connection setup; consumes 1 seq number). |
| **ACK** | Acknowledgement field is valid. |
| **FIN** | Graceful finish—sender has no more data to send (consumes 1 seq number). |
| **RST** | Abrupt reset / abort connection (e.g., port closed, invalid state). |
| **PSH** | Push buffered data immediately to receiving application. |
| **URG** | Urgent pointer field is valid (rarely used today). |
| **ECE / CWR** | ECN-Echo / Congestion Window Reduced (explicit congestion notification). |

### Key TCP States
| State | Meaning |
| :--- | :--- |
| **`LISTEN`** | Server waiting for incoming `SYN`. |
| **`SYN_SENT`** | Client sent `SYN`, waiting for `SYN-ACK`. |
| **`SYN_RECEIVED`** | Server received `SYN`, sent `SYN-ACK`, waiting for `ACK`. |
| **`ESTABLISHED`** | Connection open; bidirectional data transfer active. |
| **`FIN_WAIT_1` / `FIN_WAIT_2`** | Active closer sent `FIN` / received `ACK`, waiting for peer's `FIN`. |
| **`CLOSE_WAIT`** | Passive closer received `FIN`, waiting for local app to call `close()` (high count = app fd leak!). |
| **`LAST_ACK`** | Passive closer sent `FIN`, waiting for final `ACK`. |
| **`TIME_WAIT`** | Active closer waits **$2 \times \text{MSL}$** (~60–120s) to catch delayed segments & ensure peer got final `ACK`. |

---

## 5. HTTP Methods & Status Codes (RFC 9110)

### HTTP Methods Matrix
| Method | Safe? | Idempotent? | Cacheable? | Typical Use |
| :--- | :---: | :---: | :---: | :--- |
| **`GET`** | Yes | Yes | Yes | Retrieve resource |
| **`HEAD`** | Yes | Yes | Yes | Retrieve headers only |
| **`POST`** | No | No | Conditional | Create resource / non-idempotent action |
| **`PUT`** | No | Yes | No | Full replace (or upsert) at known URI |
| **`DELETE`** | No | Yes | No | Remove resource |
| **`PATCH`** | No | No (usually) | No | Partial update |

### Essential HTTP Status Codes
| Code | Meaning | Key Interview Note |
| :---: | :--- | :--- |
| **200 / 201 / 204** | OK / Created / No Content | `204` has no response body (common for `DELETE`). |
| **301 / 302** | Moved Permanently / Found | Legacy `301`/`302` may rewrite `POST` -> `GET`. |
| **304** | Not Modified | Conditional `GET` (`If-None-Match` / `ETag`) cache hit. |
| **307 / 308** | Temp / Perm Redirect (Strict) | Strictly preserves HTTP method (`POST` stays `POST`). |
| **400 / 401 / 403 / 404** | Bad Request / Unauthorized / Forbidden / Not Found | `401` = unauthenticated; `403` = authenticated but lacks permission. |
| **409 / 422 / 429** | Conflict / Unprocessable Content / Too Many Requests | `429` pairs with `Retry-After` for rate limiting. |
| **500 / 502 / 503 / 504** | Internal Error / Bad Gateway / Unavailable / Gateway Timeout | `502` = invalid upstream response; `504` = upstream timeout. |

---

## 6. Core Networking Formulas

| Formula | Equation | Variables & Notes |
| :--- | :--- | :--- |
| **Transmission Delay** | $d_{\text{trans}} = \frac{L}{R}$ | $L$ = packet bits, $R$ = link rate (bps) |
| **Propagation Delay** | $d_{\text{prop}} = \frac{d}{s}$ | $d$ = distance (m), $s \approx 2 \times 10^8\text{ m/s}$ in fiber/copper |
| **Bandwidth-Delay Product** | $\text{BDP} = R \times \text{RTT}$ | Bits "in flight" needed to fill the pipe (sizes TCP window) |
| **Stop-and-Wait Utilization** | $U = \frac{d_{\text{trans}}}{d_{\text{trans}} + \text{RTT}} = \frac{1}{1 + 2a}$ | $a = d_{\text{prop}} / d_{\text{trans}}$ |
| **Sliding Window Utilization** | $U = \min\left(1, \frac{W \times d_{\text{trans}}}{d_{\text{trans}} + \text{RTT}}\right)$ | $W$ = window size in frames |
| **Nyquist Max Bitrate (Noiseless)** | $C = 2 B \log_2(M)$ | $B$ = bandwidth (Hz), $M$ = signal levels |
| **Shannon Capacity (Noisy)** | $C = B \log_2(1 + \text{SNR})$ | $\text{SNR} = 10^{\text{SNR}_{\text{dB}}/10}$ (linear ratio!) |
| **Usable IPv4 Hosts** | $2^{(32 - p)} - 2$ | $p$ = CIDR prefix; subtract 5 in AWS/cloud VPCs |

---
**Navigation:** [Module Index](./README.md) | [Previous Module: Interview Bank](../08-interview-bank/README.md) | [Course Index](../README.md)
