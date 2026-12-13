# Insecure Deserialisation

> **Summary:** Insecure Deserialisation (`A08:2025` Software or Data Integrity Failures) occurs when an application reconstructs native objects from untrusted byte streams without cryptographic integrity checks or strict type allowlists, enabling state tampering or gadget-chain code execution; prevented by using pure data formats (JSON) and schema validation.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [OWASP Top 10:2025 Overview](./00-owasp-top-10-overview.md), [Security Misconfiguration](./06-security-misconfiguration.md) |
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
**Serialisation** converts an in-memory object into a byte stream or text format for storage or network transport; **deserialisation** reconstructs that object back into memory. **Insecure Deserialisation** (CWE-502, mapped under **`A08:2025` Software or Data Integrity Failures**) happens when an application deserialises untrusted, user-controllable data using native object-graph formats (such as Java `ObjectInputStream`, Python `pickle`, PHP `unserialize()`, or .NET `BinaryFormatter`) without verifying integrity or restricting allowed classes.

---

## 2. Why It Exists
Native binary or object-graph serialisers were designed for convenience between trusted processes: they encode not only *data fields* (like `username`) but also *arbitrary class types* and lifecycle hooks (`readObject()`, `__wakeup()`, `__reduce__()`). When developers store serialised objects in cookies, hidden form fields, or message queues exposed to untrusted clients, an attacker can substitute unexpected class types already present on the server's classpath.

---

## 3. Intuition & Analogy
Imagine a flat-pack furniture kit. A **pure data format (JSON)** is like receiving a parts list (`{"wood": 4, "screws": 8}`) that your own safe assembly instructions turn into a chair—it can never build anything else. **Native object deserialisation** is like letting anyone mail you a sealed box containing *both* the parts *and* self-executing assembly robots (`__reduce__`) that automatically run power tools the moment you open the box.

---

## 4. How It Works
```mermaid
flowchart LR
    A["Untrusted Input Stream"] --> B{"Data Format & Integrity Check"}
    B -- "Native Object Format (pickle / Java OIS)<br/>No Signature / No Type Allowlist" --> C["Instantiates Arbitrary Classes<br/>Triggers Lifecycle Hooks / Gadget Chains"]
    C --> D["State Tampering, DoS, or RCE"]
    B -- "Pure Data Format (JSON) + Schema Validation<br/>or HMAC-Signed Payload" --> E["Safe Typed DTO"]
```

### Why Gadget Chains Work (Conceptual)
Even if the application's own `User` class is harmless, native deserialisers can instantiate *any* serialisable class available in the runtime or third-party libraries (e.g., Apache Commons, standard library helpers). Chaining existing classes' lifecycle methods (`readObject` -> `hashCode` -> `invoke`)—known as a **gadget chain**—can trigger unintended file writes, SSRF, or command execution *before* the application's own type cast (`(User) obj`) even runs!

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Serialisation / Deserialisation** | Converting an in-memory object to/from a transferable byte or text format. |
| **Gadget Chain** | A sequence of existing, legitimate classes on the server's classpath whose deserialisation/lifecycle hooks combine to perform an unintended action. |
| **Lifecycle Hook / Magic Method** | Methods automatically invoked during deserialisation (e.g., Java `readObject()`, Python `__reduce__()`, PHP `__wakeup()`). |
| **Look-Ahead Deserialisation** | Inspecting and allowlisting the class name *before* instantiating it (e.g., Java `ObjectInputFilter`). |
| **Data-Only Format** | Formats like JSON, Protocol Buffers, or MessagePack that represent primitive values and maps without executable class types or lifecycle hooks. |

---

## 6. Worked Example / Numerical
Consider a web app storing a user's preferences in a Base64-encoded cookie:

**Unsafe pattern (Python `pickle` / native object stream):**
```pseudo
# Vulnerable: deserialises arbitrary pickled objects from a client cookie
raw_bytes = base64_decode(request.cookies["prefs"])
prefs = pickle.loads(raw_bytes)   # UNSAFE: can execute arbitrary __reduce__ hooks
```
Even if the app expects a `dict`, `pickle.loads()` executes object-reconstruction instructions embedded in the byte stream first.

**Safe pattern (JSON + Schema Validation + Integrity if needed):**
```pseudo
# Safe: parse as pure JSON data and validate against a strict schema
raw_json = base64_decode(request.cookies["prefs"])
data = json.loads(raw_json)       # Only produces dict/list/str/int/bool/null
prefs = PrefsSchema.validate(data)
```
If the server *must* trust state stored on the client (e.g., a stateless session token), wrap the JSON in an **HMAC-SHA256 signature** (or authenticated encryption like AES-GCM) using a server-side secret key and verify the signature in constant time *before* parsing.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Approach | Security | Trade-Offs |
| :--- | :--- | :--- |
| **Use Data-Only Formats (JSON / Protobuf)** | Eliminates arbitrary class instantiation | Requires explicit mapping to application DTOs |
| **HMAC / Digital Signature Before Deserialising** | Ensures integrity (only server-created payloads accepted) | Requires key management/rotation; useless if the signing key leaks |
| **Type Allowlists (`ObjectInputFilter`, `yaml.safe_load`)** | Restricts allowed classes | Can still be risky if an allowlisted class itself has dangerous behaviour |
| **Native Binary Formats (`BinaryFormatter`, `pickle`)** | **Unsafe for untrusted input** | Fast for internal trusted IPC only; should be banned on trust boundaries |

---

## 8. Comparison Table
| Format / API | Supports Arbitrary Class Instantiation? | Safe for Untrusted Input? |
| :--- | :---: | :---: |
| **JSON (`json.loads`, `JSON.parse`)** | No (primitives, arrays, objects only) | **Yes** (with schema & size validation) |
| **Protocol Buffers (Protobuf)** | No (fixed `.proto` schema) | **Yes** |
| **YAML (`yaml.safe_load`)** | No (when using `safe_load`) | **Yes** (never use `yaml.load` / `UnsafeLoader`) |
| **Python `pickle`** | Yes (`__reduce__`) | **No** |
| **Java `ObjectInputStream`** | Yes (`readObject`) | **No** (unless strictly filtered + isolated, prefer JSON) |
| **PHP `unserialize()`** | Yes (`__wakeup`, `__destruct`) | **No** (prefer `json_decode`) |
| **.NET `BinaryFormatter`** | Yes | **No** (deprecated by Microsoft for security reasons) |

---

## 9. Real-World Usage
- **YAML Parsers:** Python's `PyYAML` introduced `yaml.safe_load()` and deprecated calling `yaml.load()` without an explicit `Loader`, because full YAML tags can instantiate arbitrary Python objects.
- **Java `ObjectInputFilter` (JEP 290):** Modern JVMs provide look-ahead deserialisation filters to limit object depth, array sizes, and allowlisted classes—though new services overwhelmingly use JSON (Jackson without `enableDefaultTyping`) or Protobuf.
- **Session & Cache Hardening:** Frameworks like Django switched default cookie serialisation from `pickle` to signed JSON (`JSONSerializer`).

---

## 10. Common Misconceptions
1. **"Base64-encoding a serialised object protects it."** — False. Base64 is encoding, not encryption or integrity protection; anyone can decode, modify, and re-encode it.
2. **"Casting the result `(User) ois.readObject()` prevents attacks."** — False. Lifecycle hooks and gadget chains execute *inside* `readObject()` *before* the type cast happens.
3. **"Deserialisation only causes RCE."** — False. Even without RCE, tampering with serialised object fields can cause privilege escalation (changing `role`), DoS (deeply nested structures / "billion laughs" style expansion), or arbitrary file deletion.

---

## 11. Quick Revision
- **Insecure Deserialisation (`A08:2025`)** occurs when untrusted data is reconstructed into native objects without integrity checks or type restrictions.
- **Danger:** Lifecycle hooks (`readObject`, `__reduce__`, `__wakeup`) run *during* deserialisation, enabling **gadget chains** before type casts occur.
- **Primary defence:** **Do not deserialise untrusted data with native object serialisers**—use **data-only formats (JSON, Protobuf)** with schema validation.
- **If client-stored state is required:** Sign with **HMAC** (or encrypt with **AES-GCM**) and verify the tag *before* parsing.
- **Never use `yaml.load()`** on untrusted YAML—always use `yaml.safe_load()`.
- **1-Minute Spoken Interview Answer:** "Insecure deserialisation, under A08:2025 Software or Data Integrity Failures, happens when an app reconstructs native objects from untrusted input using formats like Java ObjectInputStream, Python pickle, or PHP unserialize. Because those formats instantiate arbitrary classes and invoke lifecycle hooks like `readObject` or `__reduce__` before any type cast runs, attackers can abuse existing library classes—called gadget chains—for tampering, DoS, or code execution. The best defence is avoiding native object serialisers on trust boundaries altogether: use data-only formats like JSON or Protobuf with strict schema validation, and if state must travel through untrusted clients, verify an HMAC signature before parsing."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is insecure deserialisation, and why is it dangerous?</summary>

- **Concise Answer (2–5 sentences):** Insecure deserialisation occurs when an application deserialises untrusted data into native programming-language objects without verifying integrity or restricting allowed types. Unlike JSON, native serialisers encode class types and automatically invoke lifecycle methods during reconstruction. This allows untrusted input to manipulate object state, trigger denial of service, or chain existing classes into executing unintended code.
- **Go Deeper:** It sits under `A08:2025` Software or Data Integrity Failures because the application trusts the integrity of a complex serialised payload from an untrusted source.
- **Likely Follow-Up:** *What is the simplest way to eliminate this risk in a new API?* — Use JSON or Protocol Buffers instead of native object serialisation.
- **Common Trap:** Thinking Base64 encoding or HTTPS prevents insecure deserialisation (HTTPS only protects transit, not a malicious client sending a crafted payload).
</details>

<details>
<summary>2. [Basic] Why doesn't casting the deserialised object (e.g., `(User) readObject()`) stop exploitation?</summary>

- **Concise Answer (2–5 sentences):** Because the deserialiser must instantiate the object and invoke its deserialisation lifecycle hooks (`readObject()`, `__wakeup()`, `__reduce__()`) *before* returning the object to the caller. Any gadget chain executes during `readObject()` itself, long before the JVM or runtime reaches the type-cast check.
- **Go Deeper:** Even if a `ClassCastException` is thrown immediately afterward, the side effect has already occurred.
- **Likely Follow-Up:** *How does look-ahead deserialisation help in Java?* — `ObjectInputFilter` checks the class name *before* instantiating it, rejecting any class not on an explicit allowlist.
- **Common Trap:** Assuming type-safe languages like Java or C# are immune because of static typing.
</details>

<details>
<summary>3. [Basic] Why is `yaml.safe_load()` required instead of `yaml.load()` for untrusted YAML?</summary>

- **Concise Answer (2–5 sentences):** Standard YAML supports type tags (such as `!!python/object/apply:...`) that instruct full YAML loaders to instantiate arbitrary classes or invoke functions during parsing. `yaml.safe_load()` restricts parsing strictly to standard YAML data types (strings, numbers, lists, dictionaries), eliminating arbitrary object instantiation.
- **Go Deeper:** Similar caution applies to JSON libraries that support polymorphic type metadata, such as Jackson's `enableDefaultTyping()` or `JsonTypeInfo.Id.CLASS`.
- **Likely Follow-Up:** *Is `JSON.parse()` vulnerable to gadget chains?* — Standard `JSON.parse()` only creates plain objects/arrays/primitives, so it is safe against class-instantiation gadget chains (though you should still guard against huge payloads and prototype pollution in JS object merging).
- **Common Trap:** Using `yaml.load(data, Loader=yaml.FullLoader)` on untrusted input when `SafeLoader` / `safe_load()` is meant.
</details>

<details>
<summary>4. [Intermediate] What is a "gadget chain" in deserialisation?</summary>

- **Concise Answer (2–5 sentences):** A gadget chain is a sequence of legitimate, existing classes already present in the application's classpath or dependencies that can be linked together during deserialisation. Each class ("gadget") performs a small step inside its lifecycle or helper methods (`readObject`, `compare`, `hashCode`) until the final gadget triggers a dangerous sink like reflection or file I/O.
- **Go Deeper:** This is why removing a vulnerable custom class isn't enough—the gadgets usually live in common third-party libraries (like logging or utility JARs).
- **Likely Follow-Up:** *How do you defend against gadget chains if you don't know which libraries contain gadgets?* — Never deserialise untrusted data with native object serialisers; switch to JSON/Protobuf or enforce a strict class allowlist.
- **Common Trap:** Thinking an attacker must upload new code to the server for deserialisation RCE—gadget chains reuse code already on the server.
</details>

<details>
<summary>5. [Intermediate] How can HMAC signing protect serialised tokens, and what are its limits?</summary>

- **Concise Answer (2–5 sentences):** Computing an HMAC-SHA256 over the serialised payload using a server-side secret key—and verifying that HMAC in constant time *before* calling the deserialiser—ensures that only payloads created by the server are ever deserialised. Its limit is key security: if the signing key leaks (or is hardcoded/weak), an attacker can forge valid signatures and exploit the deserialiser.
- **Go Deeper:** Even with HMAC signing, switching the underlying format from `pickle`/Java OIS to signed JSON is strongly preferred as defence in depth.
- **Likely Follow-Up:** *In what order should you verify and deserialise?* — Always **verify the HMAC first**, then deserialise (Encrypt-then-MAC / Verify-then-Parse).
- **Common Trap:** Verifying a signature *after* deserialising, which still exposes the deserialiser to unauthenticated input.
</details>

<details>
<summary>6. [Intermediate] What is polymorphic JSON deserialisation, and why is it risky?</summary>

- **Concise Answer (2–5 sentences):** Polymorphic deserialisation occurs when a JSON library (like Jackson with `enableDefaultTyping` or Newtonsoft.Json with `TypeNameHandling.All`) reads a `@class` or `$type` field from the JSON to decide which concrete class to instantiate. If untrusted users can supply arbitrary class names, it re-introduces the exact same gadget-chain risks as binary deserialisation.
- **Go Deeper:** If polymorphism is genuinely required in JSON, map a small enum/discriminator string (e.g., `"type": "card" | "bank"`) explicitly to an allowlisted set of DTO subclasses.
- **Likely Follow-Up:** *Is Jackson safe by default?* — Yes, as long as `enableDefaultTyping()` / `activateDefaultTyping()` is not enabled and `@JsonTypeInfo` does not allow unrestricted `CLASS` resolution.
- **Common Trap:** Enabling `TypeNameHandling.Auto` or `DefaultTyping` globally for convenience.
</details>

<details>
<summary>7. [Advanced] How does deserialisation cause Denial of Service (DoS) even without gadget chains?</summary>

- **Concise Answer (2–5 sentences):** Untrusted payloads can specify massive array allocations, deeply nested object graphs (stack overflow), or hash-collision keys that consume huge CPU or memory during parsing—even in safe formats or filtered deserialisers. Mitigate this by enforcing strict request body size limits, maximum recursion depth, and object-count/array-length limits in the parser.
- **Go Deeper:** In Java `ObjectInputFilter`, parameters like `maxdepth`, `maxarray`, and `maxbytes` specifically cap resource consumption.
- **Likely Follow-Up:** *What is the XML equivalent?* — The "Billion Laughs" entity-expansion attack, prevented by disabling DTDs and external entities (XXE).
- **Common Trap:** Assuming JSON parsers need no size or depth limits.
</details>

<details>
<summary>8. [Advanced] You inherit a legacy Java service using `ObjectInputStream` over a message queue. How do you harden it without an immediate rewrite?</summary>

- **Concise Answer (2–5 sentences):** First, ensure the message queue is authenticated and inaccessible to untrusted external producers. Second, apply a strict `ObjectInputFilter` allowlisting only the exact expected DTO classes (and setting `maxdepth`/`maxarray` limits) while rejecting everything else (`REJECTED`). Third, add HMAC integrity verification on messages from producers, and plan a phased migration to JSON or Protobuf.
- **Go Deeper:** Using `ObjectInputFilter.Config.setSerialFilter()` sets a JVM-wide fallback filter so no forgotten `ObjectInputStream` runs unfiltered.
- **Likely Follow-Up:** *Why use an allowlist instead of a blocklist of known gadget classes?* — New gadget chains are discovered regularly; a blocklist is always incomplete.
- **Common Trap:** Only blocking a few famous gadget classes like `CommonsCollections`.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A Flask app stores user shopping-cart state in a cookie using `base64.b64encode(pickle.dumps(cart))` and reads it with `pickle.loads(base64.b64decode(cookie))`. Why is this critical, and how should it be redesigned?
- **Solution:** `pickle.loads()` on untrusted cookie data allows arbitrary object reconstruction and code execution (`__reduce__`). **Fix:** Replace `pickle` with `json.dumps`/`json.loads` over a strict schema, and sign (or encrypt) the cookie with a server-side secret key (or store the cart server-side keyed by an opaque `HttpOnly` session ID).

**Problem 2:** A developer switches from Java `ObjectInputStream` to Jackson JSON, but enables `objectMapper.enableDefaultTyping()` so polymorphic subclasses deserialise automatically. Is the app safe?
- **Solution:** **No.** `enableDefaultTyping()` allows untrusted JSON to specify arbitrary Java class names, re-introducing deserialisation gadget risks. **Fix:** Disable default typing and use explicit `@JsonSubTypes` with a fixed allowlist of safe DTO subclasses.

---

## 14. Further Reading
- [OWASP Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html)
- [OWASP Top 10:2025 — A08 Software or Data Integrity Failures](https://owasp.org/Top10/)
- [Microsoft: BinaryFormatter Security Guide](https://learn.microsoft.com/en-us/dotnet/standard/serialization/binaryformatter-security-guide)

---
**Navigation:** [Previous: Security Misconfiguration](./06-security-misconfiguration.md) | [Module Index](./README.md) | [Next: File Upload Risks](./08-file-upload-risks.md)
