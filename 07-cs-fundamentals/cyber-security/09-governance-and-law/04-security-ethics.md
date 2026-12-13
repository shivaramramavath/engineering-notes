# Security Ethics and Coordinated Vulnerability Disclosure

> **Summary:** Security ethics defines the professional and legal boundaries of defensive security work, centered on explicit authorization, data minimization, and Coordinated Vulnerability Disclosure (CVD).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [CIA Triad](../00-foundations/00-cia-triad.md), [Threats, Vulnerabilities, and Risk](../00-foundations/01-threats-vulnerabilities-and-risk.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–25 min |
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
**Security Ethics** is the set of professional norms, legal boundaries, and moral duties governing how security practitioners, software engineers, and researchers discover, test, and report vulnerabilities.

At its core is **Coordinated Vulnerability Disclosure (CVD)** (often called "responsible disclosure"): a collaborative process in which a finder privately reports a newly discovered vulnerability to the affected vendor or maintainer, giving them a reasonable remediation window (commonly **90 days**) to develop and deploy a fix before public details are released.

## 2. Why It Exists
- **Protecting Users First:** Dropping zero-day exploit details publicly before a patch exists ("full disclosure") exposes millions of users to immediate attack; conversely, hiding bugs forever ("non-disclosure") leaves users permanently vulnerable. CVD balances both risks.
- **Authorization Boundary:** Without explicit permission, probing or accessing someone else's system—even with "good intentions"—can violate computer misuse laws (such as the U.S. CFAA, UK Computer Misuse Act, or India's IT Act) and cause unintended outages.
- **Trust & Safe Harbor:** Clear Vulnerability Disclosure Policies (VDPs) and **Safe Harbor** clauses assure good-faith researchers that they will not face legal retaliation for following published rules.

## 3. Intuition & Analogy
Imagine walking past a bank and noticing a faulty side-door latch:
- **Malicious Exploitation:** Walking in and taking money—clearly illegal and harmful.
- **Unethical "Testing":** Picking the lock and rifling through customer safe-deposit boxes "just to prove it's insecure"—even if you don't steal anything, you violated privacy and authorization.
- **Full Disclosure (Shouting on a Megaphone):** Broadcasting the exact latch flaw to everyone on the street before the bank can fix it—criminals will arrive before the locksmith.
- **Coordinated Vulnerability Disclosure:** Quietly notifying the bank's security desk with just enough evidence to confirm the flaw, giving them a fair window to replace the lock, and only sharing lessons learned afterward so other banks can harden their doors too.

## 4. How It Works
Coordinated Vulnerability Disclosure follows a structured lifecycle (aligned with **ISO/IEC 29147** Vulnerability Disclosure, **ISO/IEC 30111** Vulnerability Handling, and **RFC 9116** `security.txt`):

```mermaid
flowchart LR
    A["1. Discovery (Within Scope / Authorized)"] --> B["2. Minimal PoC & Private Report (via security.txt / VDP)"]
    B --> C["3. Vendor Triage & Acknowledgment"]
    C --> D["4. Remediation & Patch Testing (e.g., 90-Day Window)"]
    D --> E["5. Coordinated Public Advisory & CVE Assignment"]
```

### Key Ethical & Operational Principles
1. **Explicit Authorization & Scope:** Only test systems explicitly authorized via a signed **Rules of Engagement (RoE)** (for penetration tests) or a published **Vulnerability Disclosure Policy (VDP) / Bug Bounty Scope**.
2. **Minimum Necessary Proof:** Once a vulnerability is confirmed (e.g., proving read access to a single non-sensitive test record you own), **stop immediately**. Never exfiltrate bulk user data, pivot laterally, or run destructive tests (DoS).
3. **Standardized Reporting (`security.txt` — RFC 9116):** Organizations publish `/.well-known/security.txt` with contact addresses, PGP encryption keys, policy URLs, and preferred languages so finders know exactly where to send encrypted reports.
4. **Remediation Window & Disclosure:** Industry norms (e.g., Google Project Zero, CERT/CC) commonly use a **90-day** remediation window (often with a 14-day grace period if a fix is imminent, or shorter windows like 7 days if actively exploited in the wild).
5. **Dual-Use & Whistleblowing Ethics:** Security tools and research are often *dual-use* (helpful to defenders and attackers alike). Ethical practitioners publish defensive mitigations alongside conceptual findings and handle internal security concerns through proper escalation channels without unauthorized data exfiltration.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Coordinated Vulnerability Disclosure (CVD)** | Process where finders report bugs privately to vendors and coordinate public release after a patch is available. |
| **Full Disclosure** | Publishing full vulnerability details immediately without giving the vendor prior time to patch. |
| **Vulnerability Disclosure Policy (VDP)** | Publicly posted rules explaining how external researchers can report security bugs and what systems are in scope. |
| **Safe Harbor** | Legal commitment in a VDP/bug bounty policy stating the organization will not pursue legal action against researchers acting in good faith within scope. |
| **`security.txt` (RFC 9116)** | Standard machine- and human-readable file hosted at `/.well-known/security.txt` listing security contact and policy details. |
| **CVE (Common Vulnerabilities and Exposures)** | Standardized unique identifier (e.g., `CVE-2025-12345`) assigned by a **CVE Numbering Authority (CNA)** to track a publicly known vulnerability. |
| **Embargo Period** | Agreed-upon confidential window (e.g., 90 days) during which vendor and finder withhold public details while a patch is built and distributed. |
| **Rules of Engagement (RoE)** | Signed authorization document defining scope, allowed techniques, emergency contacts, and out-of-bounds actions for a pentest. |

## 6. Worked Example / Numerical
**Scenario:** While using an open-source web framework or inspecting your own account on a SaaS platform with a public VDP (`/.well-known/security.txt`), you notice that changing `invoice_id=1042` to `invoice_id=1041` in an API request returns another customer's invoice metadata (an IDOR / Broken Object Level Authorization flaw).

### Ethical vs. Unethical Response Walkthrough
1. **Unethical / Out-of-Bounds Action (DO NOT DO):**
   - Writing a script to enumerate `invoice_id=1` to `100000` to "prove the total impact" and downloading thousands of other users' PDFs.
   - Posting the raw API endpoint and exploit curl command on social media before contacting the vendor.
   - Demanding money ("pay me $10,000 or I leak this")—which crosses into **extortion**, even if the bug is real.
2. **Ethical / Coordinated Action (DO THIS):**
   - **Stop immediately** after verifying with *one* second test account you own (e.g., Account A vs. Account B) so zero real customer data is accessed.
   - Check `https://example.com/.well-known/security.txt` for the VDP scope, Safe Harbor terms, and PGP key.
   - Submit an encrypted private report containing: endpoint, steps to reproduce using your two test accounts, impact summary, and suggested fix (enforce object-level ownership check on `invoice_id`).
   - Track the **90-day disclosure timeline**:
     - Day 0: Report submitted.
     - Day 3: Vendor acknowledges and reproduces.
     - Day 42: Vendor deploys fix and asks you to verify on your test accounts.
     - Day 60: Vendor publishes advisory + CVE credit (or Day 90 if vendor is unresponsive after good-faith reminders).

## 7. Advantages, Disadvantages & Trade-Offs
| Approach | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Coordinated Vulnerability Disclosure (CVD)** | Protects users from active exploitation while patches are built; builds collaborative trust between vendors and researchers. | Slow/unresponsive vendors can abuse embargo periods to delay fixes; complex supply-chain bugs (e.g., open-source libraries) require coordinating across many downstream maintainers. |
| **Full Disclosure** | Forces negligent vendors to act immediately when they ignore private reports; gives defenders immediate visibility to apply workarounds. | Hands attackers a ready-made blueprint before most users can patch; high risk of collateral damage. |
| **Non-Disclosure (Secrecy)** | Zero immediate attacker awareness. | Leaves users exposed to independent rediscovery by malicious actors; breeds complacency. |

## 8. Comparison Table
| Dimension | Coordinated Disclosure (CVD) | Full Disclosure | Unauthorized Testing ("Grey Hat") |
| :--- | :--- | :--- | :--- |
| **Authorization / Scope** | Follows VDP / Safe Harbor or RoE | Varies (often no prior coordination) | No permission; outside legal/policy scope |
| **Vendor Notification** | Private report first; fixed embargo (e.g., 90 days) | Simultaneous public release (0-day notice) | Often none, or unsolicited contact after intrusion |
| **User Safety** | High (patch available before public details) | Low during unpatched window | Low (may expose data or cause outages) |
| **Legal Risk to Finder** | Low (when following Safe Harbor & scope) | Moderate to High | High (computer misuse / unauthorized access laws) |

## 9. Real-World Usage
- **`security.txt` Adoption:** Major tech companies, governments, and open-source projects host `/.well-known/security.txt` (RFC 9116) so researchers never have to guess `security@` email addresses.
- **Bug Bounty & VDP Platforms:** Platforms like HackerOne, Bugcrowd, and GitHub Security Advisories streamline private triage, CVE assignment (GitHub acts as a CNA), and Safe Harbor terms.
- **Open-Source Coordinated Embargoes:** Critical infrastructure projects (Linux kernel, OpenSSL, Kubernetes) maintain private security lists to distribute patches to major OS distributions under a short embargo before public announcement.

## 10. Common Misconceptions
- **"If I don't steal data or cause damage, hacking a site to warn them is legal."** False. Unauthorized access itself is illegal in most jurisdictions regardless of noble intent—always check for an explicit VDP/Safe Harbor and stay strictly within scope.
- **"Responsible disclosure means waiting forever until the vendor feels like patching."** False. That is why the industry shifted to the term **Coordinated Vulnerability Disclosure (CVD)** with clear, time-bounded windows (commonly 90 days).
- **"Bug bounty programs are a license to run aggressive automated scanners on any endpoint."** False. Most VDPs explicitly forbid high-volume scanning, social engineering/phishing of employees, physical attacks, and Denial-of-Service testing.
- **"Publishing a CVE means publishing a weaponized exploit."** False. A CVE advisory describes the affected versions, root cause, and remediation/upgrade path without needing to hand out automated attack scripts.

## 11. Quick Revision
- **Authorization is non-negotiable:** Never test systems without explicit permission (signed RoE or published VDP/Safe Harbor).
- **Minimize impact:** Prove the bug with test accounts you own; never exfiltrate real user data, pivot, or cause DoS.
- **Coordinated Vulnerability Disclosure (CVD)** gives vendors a private remediation window (commonly **90 days**) before public advisory.
- **`/.well-known/security.txt` (RFC 9116)** is the standard way organizations publish security contact info, PGP keys, and VDP links.
- **Safe Harbor** protects good-faith researchers who follow VDP rules; **extortion** ("pay me or I leak") invalidates good faith and is criminal.
- **CVEs** are unique vulnerability IDs issued by CNAs to coordinate patching across the ecosystem.
- **1-Minute Spoken Interview Answer:** *"Security ethics centers on explicit authorization, minimizing harm, and Coordinated Vulnerability Disclosure. Even with good intentions, testing a system without permission or exfiltrating real user data crosses legal and ethical lines. Instead, ethical researchers check for a Vulnerability Disclosure Policy and Safe Harbor—often published at `/.well-known/security.txt` under RFC 9116—verify flaws using only minimal proof on their own test accounts, and report privately to give the vendor a fair remediation window, commonly 90 days, before a coordinated public advisory and CVE are released."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is Coordinated Vulnerability Disclosure (CVD), and why is it preferred over full disclosure?</summary>

- **Concise Answer (2–5 sentences):** **Coordinated Vulnerability Disclosure (CVD)** is the practice of privately reporting a security flaw to the affected vendor and waiting an agreed remediation period (commonly 90 days) before publishing details. It is preferred over **full disclosure** because it gives defenders time to build, test, and ship a patch before attackers can weaponize public details against unpatched users.
- **Go Deeper:** The term "coordinated" replaced "responsible" because both sides have responsibilities: the finder must report privately and allow reasonable time, while the vendor must triage promptly and not stall indefinitely.
- **Likely Follow-Up:** *When might a researcher disclose earlier than 90 days?* — If the vulnerability is already being actively exploited in the wild (some policies shorten the window to 7 days) or if the vendor explicitly refuses to fix or communicate.
- **Common Trap:** Thinking CVD means the vendor has veto power to suppress a bug report forever.
</details>

<details>
<summary>2. [Basic] What is `security.txt` (RFC 9116), and what information should it contain?</summary>

- **Concise Answer (2–5 sentences):** `security.txt` (standardized in **RFC 9116**) is a plain-text file placed at `/.well-known/security.txt` on a domain to tell security researchers how to report vulnerabilities. It typically includes `Contact:` (email or form URL), `Expires:` (so stale contacts are flagged), `Encryption:` (PGP key URL), `Policy:` (link to the VDP/Safe Harbor), and optionally `Acknowledgments:` or `Hiring:`.
- **Go Deeper:** Including an `Expires` timestamp is mandatory in RFC 9116 to prevent dead mailboxes from silently dropping critical vulnerability reports.
- **Likely Follow-Up:** *Why use a PGP key in `security.txt`?* — So researchers can encrypt sensitive proof-of-concept details in transit over email.
- **Common Trap:** Putting `security.txt` only in the root `/` without `/.well-known/security.txt` (RFC 9116 recommends `/.well-known/security.txt` as the primary path).
</details>

<details>
<summary>3. [Basic] What should you do the moment you discover a real vulnerability in a production system?</summary>

- **Concise Answer (2–5 sentences):** **Stop probing further** as soon as you have minimal, non-destructive proof—never dump databases, access other users' private records, or pivot into internal networks. Document the exact reproduction steps using only your own test account(s), check the organization's VDP/Safe Harbor via `security.txt`, and send a private, encrypted report to their security team.
- **Go Deeper:** If you accidentally viewed a single real user record while confirming an IDOR, note it honestly in the report, delete any local copy immediately, and do not access any additional records.
- **Likely Follow-Up:** *What if the company has no VDP and no `security.txt`?* — Do not perform any further testing; you can notify their general support/abuse contact or route the report through a national CERT (like CERT/CC or CERT-In) to mediate safely.
- **Common Trap:** Downloading "a few hundred rows" just to make a more impressive screenshot for a bug bounty payout.
</details>

<details>
<summary>4. [Intermediate] What is Safe Harbor in a Vulnerability Disclosure Policy, and what voids it?</summary>

- **Concise Answer (2–5 sentences):** **Safe Harbor** is a policy commitment stating that the organization will not initiate legal action against researchers who conduct good-faith security testing in compliance with the VDP. It is typically voided if the researcher tests out-of-scope assets, causes service disruption (DoS), accesses/exfiltrates third-party personal data, uses social engineering against staff, or demands payment/extortion.
- **Go Deeper:** Some organizations adopt standardized "Gold Standard Safe Harbor" language (e.g., disclose.io) to explicitly clarify that accidental, minor scope boundary touches made in good faith won't trigger lawsuits.
- **Likely Follow-Up:** *Does a company's Safe Harbor protect you from third-party laws if you test a third-party SaaS vendor integrated into their site?* — No; Safe Harbor only covers systems owned/controlled by the policy issuer, not external third-party vendors.
- **Common Trap:** Assuming "we have a bug bounty" means everything on the company's network (including corporate phishing or third-party integrations) is fair game.
</details>

<details>
<summary>5. [Intermediate] What is the difference between a Vulnerability Disclosure Policy (VDP) and a Bug Bounty Program?</summary>

- **Concise Answer (2–5 sentences):** A **VDP** defines the legal rules, scope, and reporting channel for anyone to submit vulnerabilities safely—without necessarily offering financial rewards. A **Bug Bounty Program** builds on a VDP by offering monetary bounties (tiered by severity) to incentivize continuous external testing. Every organization should have a VDP, even if it cannot yet afford a paid bug bounty.
- **Go Deeper:** Launching a paid bug bounty without mature internal triage and patching SLAs often overwhelms small security teams with duplicate or low-quality reports.
- **Likely Follow-Up:** *What is the difference between a public and private bug bounty?* — Public bounties are open to any researcher; private bounties are invite-only, letting teams scale triage capacity gradually.
- **Common Trap:** Thinking you need a big cash budget before you can publish a VDP and `security.txt`.
</details>

<details>
<summary>6. [Intermediate] How should an engineering team respond when they receive an unsolicited vulnerability report?</summary>

- **Concise Answer (2–5 sentences):** Respond promptly and professionally—acknowledge receipt within 24–72 hours, avoid legal threats, and triage the report on its technical merit. Reproduce the issue in staging, assess severity and whether it was exploited in logs, build and deploy a fix, and keep the reporter updated on timeline milestones. Finally, thank the researcher (and offer credit/bounty if applicable) upon coordinated disclosure.
- **Go Deeper:** Hostile or dismissive responses ("we're suing you for scanning our site") are a major reason researchers lose trust and resort to public disclosure.
- **Likely Follow-Up:** *What if the report turns out to be a false positive or out-of-scope informational finding?* — Explain clearly and politely *why* it does not pose a security risk (e.g., missing header with no exploit path) rather than closing the ticket silently.
- **Common Trap:** Ignoring external bug reports because they didn't come from an internal tool or paid pentest.
</details>

<details>
<summary>7. [Advanced] What are the ethical dilemmas of "dual-use" security tools and proof-of-concept (PoC) exploits?</summary>

- **Concise Answer (2–5 sentences):** **Dual-use** tools (like network scanners, debuggers, or vulnerability PoCs) help defenders audit and harden systems, but can also be repurposed by malicious actors to attack unpatched targets. Ethical researchers manage this tension by delaying PoC release until patches are widely deployed, publishing *detection signatures and remediation* alongside technical write-ups, and avoiding turnkey mass-exploitation scripts.
- **Go Deeper:** For example, publishing a minimal check that verifies whether a server is patched (without weaponizing remote code execution) empowers defenders to scan their own fleets while limiting immediate abuse.
- **Likely Follow-Up:** *How does this apply to AI/LLM security research?* — Publishing concrete jailbreak/prompt-injection patterns responsibly helps model providers harden guardrails, whereas sharing automated abuse kits enables scale attacks.
- **Common Trap:** Taking an extreme stance—either "never publish any security research" (which hides risks) or "release weaponized zero-days immediately."
</details>

<details>
<summary>8. [Advanced] How does an internal engineer handle a critical security flaw that management refuses to fix?</summary>

- **Concise Answer (2–5 sentences):** First, translate the technical bug into **business risk** (data exposure, regulatory fines, ALE, customer impact) and escalate through documented internal channels (Security team, CISO, Legal/Compliance, Risk Committee). Ensure the risk acceptance or deferral is formally logged with an executive owner—never take matters into your own hands by leaking internal company data or exploits publicly.
- **Go Deeper:** In regulated industries (finance, healthcare, public companies), compliance officers, internal audit, or whistleblowing hotlines exist specifically for unresolved legal/safety risks without resorting to unauthorized disclosure.
- **Likely Follow-Up:** *Why is documenting your recommendation important?* — It creates a clear audit trail showing you fulfilled your professional duty of care and ensures accountability sits with the authorized risk owner.
- **Common Trap:** Threatening to go to the press or leaking proprietary source code, which violates employment/NDA agreements and harms users.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Write a valid `/.well-known/security.txt` (RFC 9116) snippet for `acme-example.com` with a security email, PGP key URL, VDP policy URL, and an expiration date.
- **Solution:**
```text
Contact: mailto:security@acme-example.com
Expires: 2027-12-31T23:59:59Z
Encryption: https://acme-example.com/.well-known/pgp-key.txt
Policy: https://acme-example.com/security-policy
Preferred-Languages: en
Canonical: https://acme-example.com/.well-known/security.txt
```

**Problem 2:** A researcher finds a stored XSS vulnerability on a company's public VDP scope. To demonstrate impact, they consider injecting a payload that steals every visitor's session cookie and posts it to their own server for 24 hours. Evaluate this plan and propose the ethical alternative.
- **Solution:** Stealing *other users'* session cookies violates scope, user privacy, and Safe Harbor—even if done "for proof." The ethical alternative is to trigger a harmless, isolated proof on **their own test account** (e.g., `alert(document.domain)` or reading a non-sensitive test cookie in a private draft/profile page visible only to their own test session) and stop immediately.

## 14. Further Reading
- [RFC 9116: A File Format to Aid in Security Vulnerability Disclosure (`security.txt`)](https://www.rfc-editor.org/rfc/rfc9116)
- [CISA Coordinated Vulnerability Disclosure Process](https://www.cisa.gov/coordinated-vulnerability-disclosure-process)
- [CERT Guide to Coordinated Vulnerability Disclosure](https://vuls.cert.org/confluence/display/CVD)

---
**Navigation:** [Previous: Privacy Law Overview](./03-privacy-law-overview.md) | [Module Index](./README.md) | [Next: —](./README.md)
