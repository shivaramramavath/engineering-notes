# SSH, FTP & Telnet

> **Summary:** Telnet and FTP are legacy cleartext protocols for remote shell access and file transfer, largely superseded by **SSH** (encrypted remote shell) and **SFTP/SCP** (or FTPS) which protect credentials and data in transit.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner |
| **Prerequisites** | [Transport Layer Module](../03-transport-layer/README.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 15–25 min |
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
- **Telnet (RFC 854, TCP port 23):** A legacy virtual terminal protocol for remote command-line access that transmits keystrokes, passwords, and output in **cleartext**.
- **SSH (Secure Shell, RFC 4251–4254, TCP port 22):** An encrypted, authenticated protocol replacing Telnet for remote shell access, port forwarding/tunneling, and secure file transfer (**SFTP**, **SCP**).
- **FTP (File Transfer Protocol, RFC 959, TCP ports 21 & 20):** A legacy cleartext file transfer protocol using separate **control** and **data** connections; **FTPS** wraps FTP in TLS, while **SFTP** runs as a subsystem inside SSH.

---

## 2. Why It Exists
Early ARPANET/Internet networks operated in trusted academic environments where encryption was expensive and unnecessary:
- **Telnet** let administrators log into remote mainframes; **FTP** let users upload/download files.
- As the internet became public and untrusted, passive packet sniffers could trivially capture Telnet/FTP passwords. **SSH** was created in 1995 to provide strong encryption, host identity verification, and public-key authentication over a single TCP port (**22**).

---

## 3. Intuition & Analogy
- **Telnet:** Shouting your username, password, and commands across a crowded coffee shop—anyone nearby can hear everything.
- **FTP:** Using two separate megaphones—one to give orders ("send file X" on port 21) and a second megaphone to read the file contents aloud (data channel), all in plain English.
- **SSH / SFTP:** A soundproof armored courier tunnel (port 22) where you verify the courier's cryptographic badge (`known_hosts`) before stepping inside, and both commands and files travel encrypted through that single tunnel.

---

## 4. How It Works

### SSH Connection & Authentication Flow vs FTP Dual-Channel
```mermaid
sequenceDiagram
    participant C as Client
    participant S as SSH Server (TCP 22)

    C->>S: TCP 3-Way Handshake (port 22)
    C<->S: Version Exchange + Key Exchange (ECDHE) + Host Key Verification (~/.ssh/known_hosts)
    Note over C,S: Encrypted & Integrity-Protected Channel Established
    C->>S: User Auth (Public Key Signature / Password)
    S-->>C: Auth OK -> Interactive Shell / SFTP Subsystem / Port Forward
```

### Key Mechanics
1. **SSH (Port 22):**
   - **Host Key Verification (TOFU):** On first connection, the server presents its public host key; the client saves it in `~/.ssh/known_hosts` (Trust On First Use) to detect future Man-in-the-Middle (MitM) attacks.
   - **User Authentication:** Supports passwords or (strongly preferred) **asymmetric key pairs** (`Ed25519` / `RSA`) where the client proves possession of `~/.ssh/id_ed25519` by signing a session challenge—the private key never leaves the client.
   - **Subsystems & Tunneling:** Runs **SFTP** (SSH File Transfer Protocol) over the same encrypted port 22 stream, and supports local/remote/SOCKS port forwarding.
2. **FTP Active vs Passive Mode (Ports 21 & 20):**
   - **Control Channel (TCP 21):** Carries commands (`USER`, `PASS`, `LIST`, `RETR`) in cleartext.
   - **Active Mode:** Client opens a random port $P$ and sends `PORT P`; the *server* connects *back* from **port 20** to client port $P$. (Fails behind client NAT/firewalls!)
   - **Passive Mode (`PASV`):** Server opens an ephemeral port $Q$ and tells the client; the *client* initiates the data connection to server port $Q$. (NAT/firewall-friendly.)

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Host Key (`known_hosts`)** | Server's long-term SSH public key used by clients to verify server identity and prevent MitM. |
| **SSH Key Pair** | Client's public key (placed in server `~/.ssh/authorized_keys`) and private key (kept secret on client). |
| **SFTP** | SSH File Transfer Protocol; a binary file-access subsystem running inside an encrypted SSH session (port 22). |
| **FTPS** | FTP over TLS/SSL (ports 21/990); still uses separate control and data channels, unrelated to SSH. |
| **Active vs Passive FTP** | Determines whether the server initiates the data connection (Active, port 20) or the client does (Passive, ephemeral port). |
| **SSH Tunneling** | Encapsulating arbitrary TCP traffic (e.g., a database port) inside an encrypted SSH connection. |

---

## 6. Worked Example / Numerical

**Scenario:** A developer is behind a home NAT router (`192.168.1.50`) and connects to an FTP server (`203.0.113.10`):
1. **Active FTP failure:** Client sends `PORT 192,168,1,50,195,149` (port $195 \times 256 + 149 = 50069$). Server tries to connect from `203.0.113.10:20` to `192.168.1.50:50069`—which is a private RFC 1918 IP and blocked by the home firewall. Connection hangs.
2. **Passive FTP success:** Client sends `PASV`. Server replies `227 Entering Passive Mode (203,0,113,10,196,10)` (port $196 \times 256 + 10 = \mathbf{50186}$). Client initiates outbound TCP connection from NAT to `203.0.113.10:50186`, which succeeds.
3. **SFTP alternative:** Client connects only to `203.0.113.10:22`—one outbound TCP connection, zero NAT/firewall port headaches, and fully encrypted.

---

## 7. Advantages, Disadvantages & Trade-Offs

- **SSH Key Auth vs Password Auth:** Key-based auth (`Ed25519`) is immune to brute-force password guessing and never sends a secret over the wire, *but* requires managing public key distribution (`authorized_keys` or SSH certificates).
- **SFTP vs FTPS:** SFTP uses a single port (`22`) and is trivial to firewall; FTPS uses TLS certificates (familiar to enterprises) *but* struggles with NAT/firewalls because encrypted control channels prevent firewalls from inspecting `PASV` port numbers.
- **Telnet Today:** Never use for remote login; only occasionally used in local diagnostics (e.g., `nc` / `telnet host 80`) to test if a TCP port is open.

---

## 8. Comparison Table

| Feature | Telnet | FTP | FTPS | SFTP | SSH |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Primary Purpose** | Remote shell | File transfer | File transfer | File transfer | Remote shell / tunnels |
| **Default Port(s)** | 23 | 21 (ctrl), 20 (data) | 21 / 990 + data | **22** | **22** |
| **Encryption** | **None (Cleartext)** | **None (Cleartext)** | TLS | **SSH** | **SSH** |
| **Number of TCP Connections** | 1 | 2 (Ctrl + Data) | 2 (Ctrl + Data) | **1** | **1** |
| **Firewall / NAT Friendly** | Yes | Poor (Active fails) | Poor (encrypted `PASV`) | **Yes** | **Yes** |

---

## 9. Real-World Usage
- **Cloud & Linux Administration:** Every cloud VM (AWS EC2, GCP, Azure) uses SSH (port 22) with key-pair authentication (`Ed25519`) and password auth disabled, or SSH over identity-aware proxies (SSM / IAP).
- **Git over SSH:** Developers push/pull repositories via `git@github.com:...` using SSH key pairs.
- **Legacy Banking/Enterprise B2B:** Some legacy financial batch systems still require **SFTP** (or occasionally FTPS) for nightly CSV/EDI file drops.

---

## 10. Common Misconceptions
- **"SFTP is just FTP wrapped in SSL/TLS."** **False.** SFTP (SSH File Transfer Protocol) is a completely different protocol built as a subsystem of **SSH** on port 22. FTP wrapped in TLS is **FTPS**.
- **"SSH uses the same RSA/Ed25519 key pair to encrypt all session data."** False. Like TLS, SSH uses asymmetric keys only for authentication and ephemeral Diffie-Hellman (ECDHE) to derive fast symmetric session keys (AES/ChaCha20) for data.
- **"SSH host key warning (`REMOTE HOST IDENTIFICATION HAS CHANGED`) is harmless."** False. It means either the server was rebuilt/re-IP'd *or* an active Man-in-the-Middle attacker is intercepting your connection—always verify out-of-band before clearing `known_hosts`.

---

## 11. Quick Revision
- **Telnet (23)** and **FTP (21/20)** transmit credentials and data in **cleartext**—obsolete for production use.
- **SSH (22)** provides encrypted remote shell, port forwarding, and **SFTP** over a single firewall-friendly TCP connection.
- **SFTP** = FTP-like subsystem over **SSH (22)**; **FTPS** = legacy FTP wrapped in **TLS (21/990)**.
- **FTP Active Mode:** Server connects from port 20 to client (breaks behind NAT); **Passive Mode:** Client connects to server ephemeral port.
- **SSH `known_hosts`:** Prevents MitM via Trust On First Use (TOFU) host key verification.
- **1-Minute Spoken Interview Answer:** "Telnet (port 23) and FTP (ports 21 and 20) are legacy cleartext protocols for remote terminal access and file transfer. Because they send passwords and data unencrypted, they were replaced by SSH on port 22. SSH uses asymmetric host keys (`known_hosts`) to prevent Man-in-the-Middle attacks, ephemeral Diffie-Hellman to establish symmetric encryption, and public-key authentication so private keys never cross the network. For file transfers, SFTP runs as a subsystem over that single encrypted SSH connection on port 22, which makes it much easier to pass through NAT and firewalls than FTP or FTPS—both of which rely on separate control and data channels."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why should SSH be used instead of Telnet?</summary>

- **Concise Answer (2–5 sentences):** Telnet (port 23) sends all keystrokes, usernames, passwords, and terminal output in plaintext, allowing anyone on the network path to sniff credentials or hijack sessions. SSH (port 22) encrypts the entire session, verifies the server's identity via host keys, and supports cryptographic public-key authentication.
- **Go Deeper:** SSH also provides integrity protection (MAC/AEAD) so attackers cannot inject commands into an active session.
- **Likely Follow-Up:** Is there any valid use for the `telnet` command today? (Only as a quick local debugging tool to check if a TCP port accepts connections, though `nc` or `curl` is preferred.)
- **Common Trap:** Saying Telnet is only insecure during login.
</details>

<details>
<summary>2. [Basic] What is the difference between SFTP and FTPS?</summary>

- **Concise Answer (2–5 sentences):** **SFTP** (SSH File Transfer Protocol) is an encrypted file-transfer subsystem built on top of **SSH** using a single TCP connection on port **22**. **FTPS** is the traditional **FTP** protocol wrapped in **TLS/SSL** (ports 21/990), which still uses separate control and data connections and X.509 certificates.
- **Go Deeper:** SFTP is far friendlier to NAT and firewalls because all commands and file data multiplex over port 22, whereas FTPS requires opening ephemeral data ports.
- **Likely Follow-Up:** What about SCP? (Secure Copy Protocol; copies files over SSH, though OpenSSH has largely migrated `scp` to use the SFTP protocol under the hood.)
- **Common Trap:** Thinking SFTP stands for "Secure FTP over SSL."
</details>

<details>
<summary>3. [Intermediate] Explain Active vs Passive FTP and why Active FTP fails behind NAT.</summary>

- **Concise Answer (2–5 sentences):** FTP uses two TCP connections: a control channel (port 21) and a separate data channel. In **Active mode**, the client sends its IP and port, and the *server* initiates the data connection back from port 20—which fails when the client is behind a NAT router or stateful firewall blocking unsolicited inbound connections. In **Passive mode**, the *client* initiates both the control and data connections to the server.
- **Go Deeper:** In Passive mode, the server replies to `PASV` with an ephemeral port number so the client makes an outbound connection, which NATs allow.
- **Likely Follow-Up:** Why does FTPS complicate Passive mode for firewalls? (Firewalls normally snoop the plaintext `PASV` response on port 21 to dynamically allow the data port; with FTPS, port 21 is encrypted so the firewall cannot read the port number.)
- **Common Trap:** Confusing which side initiates the data connection in Active vs Passive mode.
</details>

<details>
<summary>4. [Intermediate] How does SSH public-key authentication work without sending the private key?</summary>

- **Concise Answer (2–5 sentences):** You place your **public key** in the server's `~/.ssh/authorized_keys` file. When connecting, the server sends a challenge (or uses the session transcript), and your client signs it with your **private key**. The server verifies the signature using your stored public key, proving identity without the private key ever leaving your machine.
- **Go Deeper:** Modern setups prefer `Ed25519` keys over RSA because they are faster, have much shorter keys (256-bit), and avoid legacy padding issues.
- **Likely Follow-Up:** What does `ssh-agent` do? (Holds decrypted private keys in memory so you don't re-type your passphrase on every SSH command.)
- **Common Trap:** Copying your *private* key (`id_ed25519`) onto the remote server.
</details>

<details>
<summary>5. [Intermediate] What is the purpose of `~/.ssh/known_hosts`?</summary>

- **Concise Answer (2–5 sentences):** `known_hosts` stores the public host keys of SSH servers you have previously connected to (Trust On First Use). On every subsequent connection, your SSH client checks that the server's presented key matches the stored key, alerting you and aborting if it changes—which protects against Man-in-the-Middle attacks.
- **Go Deeper:** In large organizations, instead of TOFU (`known_hosts`), teams use **SSH Certificates** signed by an internal SSH CA so clients automatically trust any host signed by that CA.
- **Likely Follow-Up:** Does SSH use X.509 CAs like HTTPS by default? (No, standard SSH uses raw host keys and TOFU unless SSH CA certificates are configured.)
- **Common Trap:** Blindly running `ssh-keygen -R` to delete a changed host key without checking why it changed.
</details>

<details>
<summary>6. [Intermediate] What is SSH Port Forwarding (Tunneling), and give a practical use case.</summary>

- **Concise Answer (2–5 sentences):** SSH tunneling wraps an arbitrary TCP connection inside an encrypted SSH session. A common use case is **local port forwarding** (`ssh -L 5432:db.internal:5432 bastion`), which lets a developer securely connect their local SQL client to `localhost:5432` and reach a private database behind a bastion host without exposing port 5432 to the internet.
- **Go Deeper:** SSH also supports **remote forwarding** (`-R`) to expose a local port on a remote server, and **dynamic forwarding** (`-D`) which acts as a local SOCKS5 proxy.
- **Likely Follow-Up:** What is a jump host / bastion (`ssh -J`)? (`ProxyJump` chains SSH through an intermediate bastion host directly to a private server without copying private keys onto the bastion.)
- **Common Trap:** Using `ssh -A` (agent forwarding) to untrusted bastion hosts where root could hijack the forwarded agent socket—`ProxyJump` (`-J`) is safer.
</details>

<details>
<summary>7. [Advanced] Why does SSH need both a host key and a user key?</summary>

- **Concise Answer (2–5 sentences):** They authenticate two different directions: the **host key** authenticates the *server* to the client (preventing impersonation/MitM), while the **user key** authenticates the *client* to the server (replacing a password).
- **Go Deeper:** Just like TLS authenticates the server via an X.509 cert and optionally the client via mTLS, SSH separates server identity (host key) from user identity (user key).
- **Likely Follow-Up:** When does host key verification happen relative to user authentication? (Host key verification and key exchange happen *first*, so user auth happens inside an already-encrypted, server-authenticated tunnel.)
- **Common Trap:** Confusing the server's `/etc/ssh/ssh_host_*` keys with the user's `~/.ssh/id_*` keys.
</details>

<details>
<summary>8. [Advanced] Why is SSH over a bastion increasingly replaced by Session Manager / Identity-Aware Proxies in cloud environments?</summary>

- **Concise Answer (2–5 sentences):** Traditional SSH requires opening inbound port 22 (even on a bastion), managing static `authorized_keys` across fleets, and lacks granular command-level audit logging. Cloud tools like AWS SSM Session Manager or Identity-Aware Proxies use outbound agent connections over HTTPS, tie access to short-lived IAM/SSO identities, and log every session keystroke centrally.
- **Go Deeper:** Zero Trust architectures prefer ephemeral, identity-bound access over long-lived static SSH keys and open inbound firewall ports.
- **Likely Follow-Up:** If you still use SSH at scale, how do you avoid static `authorized_keys`? (Use short-lived **SSH Certificates** issued by an internal CA like Vault or Teleport.)
- **Common Trap:** Leaving port `22` open to `0.0.0.0/0` on cloud instances.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** You run `ssh prod-api.example.com` and see: `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`. List two benign reasons this can happen and one malicious reason, and state what you should do before reconnecting.
   - **Solution:**
     - **Benign:** (1) The server was rebuilt/re-imaged and generated new `/etc/ssh/ssh_host_*` keys; (2) DNS or load balancing rotated the hostname to a different physical VM.
     - **Malicious:** An attacker on the network is performing an active Man-in-the-Middle attack.
     - **Action:** Do **not** blindly bypass; verify the new host key fingerprint out-of-band (e.g., via cloud console/serial log or infrastructure team) before updating `~/.ssh/known_hosts`.

2. **Problem:** A developer needs to access a Redis instance at `10.0.2.50:6379` inside a private VPC, reachable only from a bastion host `bastion.example.com`. Write the `ssh` command to forward local port `16379` to that Redis instance.
   - **Solution:**
     ```bash
     ssh -N -L 16379:10.0.2.50:6379 user@bastion.example.com
     ```
     (`-N` skips opening a remote shell; `-L` binds `localhost:16379` and forwards via the bastion to `10.0.2.50:6379`.)

---

## 14. Further Reading
- [RFC 4251: The Secure Shell (SSH) Protocol Architecture (IETF)](https://www.rfc-editor.org/rfc/rfc4251)
- [RFC 959: File Transfer Protocol (FTP) (IETF)](https://www.rfc-editor.org/rfc/rfc959)
- [OpenSSH Manual Pages](https://www.openssh.com/manual.html)

---
**Navigation:** [Previous: Email Protocols (SMTP, IMAP, POP3)](./04-email-protocols.md) | [Module Index](./README.md) | [Next: WebSockets & Server-Sent Events (SSE)](./06-websockets-and-sse.md)
