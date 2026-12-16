# 06 — Fast I/O and Contest Template in Java

> Why `Scanner` and `System.out.println` cause TLE at $N \ge 10^5$, and two verified Java I/O templates (`FastScanner` and byte-buffered `FastInput`) plus `StringBuilder` output.

| Attribute | Value |
| :--- | :--- |
| **Level** | Foundation |
| **Prerequisites** | [03 — Input Size to Complexity Cheat Sheet](./03-input-size-to-complexity-cheat.md) |
| **Estimated Time** | 20–25 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [Why `Scanner` and `System.out.println` Are Slow](#1-why-scanner-and-systemoutprintln-are-slow)
2. [Option A: `FastScanner` (`BufferedReader` + `StringTokenizer`)](#2-option-a-fastscanner-bufferedreader--stringtokenizer)
3. [Option B: Byte-Buffered `FastInput` (Maximum Speed)](#3-option-b-byte-buffered-fastinput-maximum-speed)
4. [Fast Output (`StringBuilder` + `PrintWriter`)](#4-fast-output-stringbuilder--printwriter)
5. [Ready-to-Paste Contest Template (`Main.java`)](#5-ready-to-paste-contest-template-mainjava)
6. [Benchmark & Verification](#6-benchmark--verification)
7. [Quick Revise Card](#7-quick-revise-card)

---

## 1. Why `Scanner` and `System.out.println` Are Slow

- **`java.util.Scanner`** uses regular expressions on every token and synchronizes small reads. Reading $2 \times 10^5$ integers can easily burn **1.0+ seconds** before your algorithm even starts.
- **`System.out.println` in a loop** flushes on every newline. Printing $10^5$ lines with individual `println` calls can take **0.5–1.5 seconds**.
- **Rule of thumb:**
  - For $N \le 10^5$: `FastScanner` (`BufferedReader` + `StringTokenizer`) is simple and plenty fast.
  - For $N \ge 5 \times 10^5$ or tight 1-second limits: use byte-buffered `FastInput`.
  - Always accumulate output in a `StringBuilder` and print once (or flush a `PrintWriter` wrapped around `BufferedOutputStream` at the end).

## 2. Option A: `FastScanner` (`BufferedReader` + `StringTokenizer`)

Clean, easy to type from memory, and handles arbitrary whitespace and blank lines:

```java
// FastIOTest.FastScanner
static final class FastScanner {
    private final BufferedReader br;
    private StringTokenizer st;

    FastScanner(InputStream in) {
        this.br = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8), 1 << 16);
    }

    String next() throws IOException {
        while (st == null || !st.hasMoreTokens()) {
            String line = br.readLine();
            if (line == null) return null;
            st = new StringTokenizer(line);
        }
        return st.nextToken();
    }

    int nextInt() throws IOException {
        return Integer.parseInt(next());
    }

    long nextLong() throws IOException {
        return Long.parseLong(next());
    }

    String nextLine() throws IOException {
        st = null;
        return br.readLine();
    }
}
```

## 3. Option B: Byte-Buffered `FastInput` (Maximum Speed)

Avoids creating `String` and `StringTokenizer` objects per integer — reads raw ASCII bytes directly into `int` / `long`:

```java
// FastIOTest.FastInput
static final class FastInput {
    private final InputStream in;
    private final byte[] buf = new byte[1 << 16];
    private int ptr = 0;
    private int len = 0;

    FastInput(InputStream in) {
        this.in = new BufferedInputStream(in, 1 << 16);
    }

    private int readByte() throws IOException {
        if (ptr >= len) {
            len = in.read(buf);
            ptr = 0;
            if (len <= 0) return -1;
        }
        return buf[ptr++];
    }

    int nextInt() throws IOException {
        int c = readByte();
        while (c >= 0 && c <= ' ') {
            c = readByte();
        }
        if (c < 0) throw new IOException("EOF");
        int sign = 1;
        if (c == '-') {
            sign = -1;
            c = readByte();
        }
        int res = 0;
        while (c >= '0' && c <= '9') {
            res = res * 10 + (c - '0');
            c = readByte();
        }
        return res * sign;
    }

    long nextLong() throws IOException {
        int c = readByte();
        while (c >= 0 && c <= ' ') {
            c = readByte();
        }
        if (c < 0) throw new IOException("EOF");
        long sign = 1;
        if (c == '-') {
            sign = -1;
            c = readByte();
        }
        long res = 0;
        while (c >= '0' && c <= '9') {
            res = res * 10 + (c - '0');
            c = readByte();
        }
        return res * sign;
    }
}
```

## 4. Fast Output (`StringBuilder` + `PrintWriter`)

Never build output with `ans += x + "\n"` (that is $O(N^2)$ string copying). Always use `StringBuilder`:

```java
// FastOutput pattern
PrintWriter out = new PrintWriter(new BufferedOutputStream(System.out));
StringBuilder sb = new StringBuilder();
for (int i = 0; i < n; i++) {
    sb.append(ans[i]).append('\n');
}
out.print(sb);
out.flush();
```

## 5. Ready-to-Paste Contest Template (`Main.java`)

```java
// Main.java — Competitive Programming Starter Template
import java.io.BufferedOutputStream;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.io.PrintWriter;
import java.nio.charset.StandardCharsets;
import java.util.StringTokenizer;

public class Main {
    public static void main(String[] args) throws Exception {
        FastScanner in = new FastScanner(System.in);
        PrintWriter out = new PrintWriter(new BufferedOutputStream(System.out));
        StringBuilder sb = new StringBuilder();

        int t = in.nextInt();
        while (t-- > 0) {
            int n = in.nextInt();
            long sum = 0;
            for (int i = 0; i < n; i++) {
                sum += in.nextLong();
            }
            sb.append(sum).append('\n');
        }

        out.print(sb);
        out.flush();
    }

    static final class FastScanner {
        private final BufferedReader br;
        private StringTokenizer st;

        FastScanner(InputStream in) {
            this.br = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8), 1 << 16);
        }

        String next() throws IOException {
            while (st == null || !st.hasMoreTokens()) {
                String line = br.readLine();
                if (line == null) return null;
                st = new StringTokenizer(line);
            }
            return st.nextToken();
        }

        int nextInt() throws IOException { return Integer.parseInt(next()); }
        long nextLong() throws IOException { return Long.parseLong(next()); }
    }
}
```

## 6. Benchmark & Verification

Both `FastScanner` and `FastInput` (plus `StringBuilder` + `PrintWriter` output) were verified in `E:\Learning\dsa-java-scratch\` on negative numbers, extra whitespace/blank lines, `Long.MIN_VALUE`, and a 1,000,000-integer sum benchmark:

**Verified:** Unit tests (negatives, whitespace, `Long.MIN_VALUE`) + N=1,000,000 integer sum benchmark passed on JDK 25.0.1 LTS (`FastScanner`: 80.0 ms, `FastInput`: 19.0 ms indicative).

## 7. Quick Revise Card

- **Never use `Scanner`** for $N \ge 10^4$ in timed contests.
- **Default Choice:** `FastScanner` (`BufferedReader` + `StringTokenizer`) for clean code up to $N \approx 5 \times 10^5$.
- **Max-Speed Choice:** `FastInput` (byte buffer) for $N = 10^6+$ (~4x faster than `FastScanner` in our benchmark).
- **Output:** `StringBuilder` + single `out.print(sb); out.flush();`.

---

**Navigation:** [<- Previous](./05-testing-your-own-solutions.md) | [Module Index](./README.md) | [Next ->](./07-interview-communication-tips.md)
