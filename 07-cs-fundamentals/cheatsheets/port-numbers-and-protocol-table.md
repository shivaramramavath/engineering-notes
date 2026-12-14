# Port Numbers, Protocols & RFC Quick Table

> **Summary:** Well-known TCP/UDP ports, verified IETF RFCs, OSI vs TCP/IP layer mapping, and HTTP status codes for networking interviews.

---

## Table of Contents

1. [Well-Known TCP/UDP Ports & Protocols](#1-well-known-tcpudp-ports--protocols)
2. [Verified IETF RFCs Reference](#2-verified-ietf-rfcs-reference)
3. [OSI 7-Layer vs TCP/IP 4-Layer Mapping](#3-osi-7-layer-vs-tcpip-4-layer-mapping)
4. [HTTP Status Codes (RFC 9110)](#4-http-status-codes-rfc-9110)

---

## 1. Well-Known TCP/UDP Ports & Protocols

*Port ranges: Well-Known (`0–1023`), Registered (`1024–49151`), Dynamic/Ephemeral (`49152–65535`).*

| Port | Transport | Protocol | Purpose |
| :--- | :--- | :--- | :--- |
| **20 / 21** | TCP | FTP | File Transfer Protocol (`20` data, `21` control; unencrypted) |
| **22** | TCP | SSH / SFTP / SCP | Encrypted remote shell and file transfer |
| **23** | TCP | Telnet | Unencrypted remote terminal (legacy; replaced by SSH) |
| **25** | TCP | SMTP | Server-to-server email relay |
| **53** | UDP / TCP | DNS | Domain Name System (UDP for queries; TCP for >512 B/DNSSEC/AXFR) |
| **67 / 68** | UDP | DHCP | Dynamic IP assignment (`67` server, `68` client) |
| **80** | TCP | HTTP | Unencrypted web traffic |
| **110** | TCP | POP3 | Email retrieval (downloads & deletes by default; unencrypted) |
| **123** | UDP | NTP | Network Time Protocol (clock synchronisation) |
| **143** | TCP | IMAP | Email retrieval (keeps mail on server; unencrypted) |
| **161 / 162** | UDP | SNMP | Network device monitoring (`161` polling, `162` traps) |
| **179** | TCP | BGP | Border Gateway Protocol (inter-AS routing) |
| **389** | TCP / UDP | LDAP | Directory services (unencrypted; use `636` LDAPS) |
| **443** | TCP / UDP | HTTPS / HTTP/3 | Encrypted web traffic (TCP for TLS; UDP for QUIC/HTTP/3) |
| **445** | TCP | SMB | Windows/Samba file sharing |
| **587** | TCP | SMTP (Submission) | Authenticated client-to-server email submission (STARTTLS) |
| **636** | TCP | LDAPS | LDAP over TLS |
| **993 / 995** | TCP | IMAPS / POP3S | Encrypted IMAP (`993`) and POP3 (`995`) over TLS |
| **1433** | TCP | MS SQL Server | Microsoft SQL Server database connections |
| **3306** | TCP | MySQL | MySQL / MariaDB database connections |
| **3389** | TCP / UDP | RDP | Remote Desktop Protocol |
| **5432** | TCP | PostgreSQL | PostgreSQL database connections |
| **6379** | TCP | Redis | Redis in-memory key-value store |
| **27017** | TCP | MongoDB | MongoDB database connections |

---

## 2. Verified IETF RFCs Reference

| Protocol / Standard | Current RFC | Key Facts |
| :--- | :--- | :--- |
| **TCP** | **RFC 9293** | Obsoletes RFC 793; defines 3-way handshake, sliding window, state machine |
| **TLS 1.3** | **RFC 8446** | 1-RTT handshake, optional 0-RTT (replay caveats), drops static RSA, CBC, RC4, SHA-1 |
| **QUIC** | **RFC 9000** | UDP-based encrypted multiplexed transport; eliminates transport HoL blocking |
| **HTTP Semantics** | **RFC 9110** | Defines methods, status codes, headers, caching across HTTP/1.1, 2, 3 (obsoletes RFC 7230–7235) |
| **HTTP/1.1** | **RFC 9112** | Wire syntax for HTTP/1.1 message framing |
| **HTTP/2** | **RFC 9113** | Binary framing, multiplexing over 1 TCP connection, HPACK (obsoletes RFC 7540) |
| **HTTP/3** | **RFC 9114** | HTTP semantics over QUIC + QPACK header compression |
| **DNS** | **RFC 1034 / 1035** | Domain name concepts, resource records (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `PTR`) |
| **BGP-4** | **RFC 4271** | Path-vector exterior gateway routing between Autonomous Systems |

---

## 3. OSI 7-Layer vs TCP/IP 4-Layer Mapping

| OSI Layer | TCP/IP Layer | PDU | Protocols & Concepts | Key Devices |
| :--- | :--- | :--- | :--- | :--- |
| **7. Application** | **Application** | Data / Message | HTTP, DNS, SMTP, SSH, DHCP, gRPC | L7 Load Balancer, WAF, Proxy |
| **6. Presentation** | **Application** | Data | TLS encryption, JSON/Protobuf serialisation, UTF-8 | — |
| **5. Session** | **Application** | Data | Session setup/teardown, RPC checkpoints | — |
| **4. Transport** | **Transport** | Segment (TCP) / Datagram (UDP) | TCP, UDP, QUIC, Port numbers, Flow & Congestion control | L4 Load Balancer |
| **3. Network** | **Internet** | Packet | IPv4, IPv6, ICMP, ARP (L2/L3 boundary), OSPF, BGP, NAT | Router, L3 Switch |
| **2. Data Link** | **Network Access** | Frame | Ethernet (802.3), Wi-Fi (802.11), MAC address, VLAN (802.1Q) | Switch, Bridge, NIC |
| **1. Physical** | **Network Access** | Bit | Voltages, fibre-optic pulses, RF waves, RJ45 | Hub, Repeater, Cables |

---

## 4. HTTP Status Codes (RFC 9110)

| Code | Reason Phrase | Category & Interview Meaning |
| :--- | :--- | :--- |
| **1xx** | **Informational** | `101 Switching Protocols` (HTTP -> WebSocket upgrade) |
| **200** | `OK` | Standard success (`GET` body, `PUT`/`POST` result) |
| **201** | `Created` | Resource created (typically includes `Location` header) |
| **204** | `No Content` | Success with empty body (common for `DELETE` or `PUT`) |
| **301** | `Moved Permanently` | Permanent redirect (clients may change `POST` to `GET`; use `308` to preserve method) |
| **302** | `Found` | Temporary redirect (use `307` to strictly preserve HTTP method) |
| **304** | `Not Modified` | Conditional `GET` (`ETag` / `If-Modified-Since`) cache hit; no body returned |
| **400** | `Bad Request` | Malformed syntax or invalid client payload |
| **401** | `Unauthorized` | **Unauthenticated** (missing or invalid credentials/token) |
| **403** | `Forbidden` | **Authenticated**, but lacks permission for the resource |
| **404** | `Not Found` | Resource does not exist (or hidden for security) |
| **409** | `Conflict` | State conflict (e.g., optimistic locking version mismatch, duplicate key) |
| **429** | `Too Many Requests` | Rate limit exceeded (pair with `Retry-After` header) |
| **500** | `Internal Server Error` | Unhandled server exception |
| **502** | `Bad Gateway` | Reverse proxy/gateway received an invalid response from upstream |
| **503** | `Service Unavailable` | Server overloaded or under maintenance (temporary) |
| **504** | `Gateway Timeout` | Reverse proxy/gateway timed out waiting for upstream response |

---

**Navigation:** [Previous: Comparison Tables Master List](./comparison-tables-master-list.md) | [Module Index](./README.md) | [Next: Acronyms & Glossary Quick List](./acronyms-and-glossary-quick-list.md)
