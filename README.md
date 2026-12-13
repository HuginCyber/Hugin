<p align="center">
  <img src="assets/og-card.png" alt="Hugin, a power tool for web security testing" width="100%">
</p>

<p align="center">
  <a href="https://hugin.nu">Website</a> &middot;
  <a href="https://hugin.nu/download">Download</a> &middot;
  <a href="https://docs.hugin.nu/docs/">Documentation</a> &middot;
  <a href="https://hugin.nu/pricing">Pricing</a>
</p>

<img src="assets/dashboard.webp" alt="Hugin's HTTP History view: captured flows with status, host, method, path, response size and timing" width="100%">

## What is Hugin?

Hugin sits between your browser and a target. It captures every request and
response, lets you change them on the way through, scans the traffic for
vulnerabilities, and replays or fuzzes anything you captured. It runs from one
Rust binary on your machine; there is no account to create and no cloud
service in the path.

The codebase is about 1.9 million lines of Rust across 40 crates. Here is what
that gives you on a test.

## Tools

### Proxy

- HTTP/1.1, HTTP/2, HTTP/3 (QUIC) and WebSocket through one proxy, plus
  WebTransport session capture
- TLS fingerprint passthrough, so a target that inspects the ClientHello sees
  your browser's TLS profile rather than a proxy's
- Chrome automation over CDP, and Marionette for Firefox, when a test needs a
  real JS environment
- Site map, request and response inspection, live tampering, match-and-replace
  rules
- Cookie jar, session macros and WebSocket message interception

### Active scanner (64 checks)

The active scanner sends payloads and files a bug only when the response
confirms it. Every finding carries the request that triggered it, so you can
replay the attack from the findings list.

| Category | Checks |
|----------|--------|
| Injection | SQLi, NoSQL, SSTI, command injection, LDAP, XPath, EL, email, SSJS, XML |
| XSS | Reflected, stored, DOM, prototype pollution (client and server) |
| Auth | JWT, OAuth, session fixation, Keycloak, mass assignment, BOLA, IDOR |
| Transport | HTTP request smuggling (CL.TE, TE.CL, H2 downgrade), H2-specific, WebSocket |
| Logic | Race conditions, CSRF, CORS, open redirect, path traversal, HPP, file upload |
| Advanced | GraphQL and authz, cache deception, cache poisoning, host header, XXE, deserialization |

### Passive scanner (47 checks)

Reads traffic without sending anything and flags missing security headers,
cleartext passwords, session tokens and other secrets in URLs, reflected input,
Referer leaks and ViewState problems.

### AI agent (176 MCP tools)

Connect opencode, Codex, Cursor or any MCP-compatible client and give the agent
Hugin's tools: capture and flow analysis, scanner control, findings triage, OOB
polling, the vault, BAC matrix testing, fingerprinting and crawling. The agent
runs in the same process, so it reaches everything the app reaches.

### Intruder

Payload generators, processors, grep matching and rate control, with sniper,
battering ram, pitchfork and cluster bomb attacks.

### Repeater

Capture, modify and replay any request over HTTP/1.1, HTTP/2 or HTTP/3, side by
side.

### Race conditions

Fire parallel requests with single-packet and last-byte-sync techniques to catch
TOCTOU bugs, rate-limit bypasses and double spends.

### Oastify (out-of-band detection)

A built-in OAST server catches blind callbacks over DNS, HTTP, HTTPS, SMTP,
LDAP, FTP, SMB and raw TCP. Nothing external to configure.

### Crawler

Static and headless-browser crawling with JS analysis, form submission, scope
expansion and anti-fingerprinting.

### Mirage (TLS fingerprint)

Mimic a real browser's TLS (JA3/JA4) and HTTP/2 fingerprints, with matching
header order, font enumeration and navigator properties. For targets whose WAF
or bot layer scores the handshake before it reads the payload.

### JS bundle engine

Capture and deminify JavaScript bundles, extract source maps, and trace DOM XSS
sinks. The bundles are also mined for endpoints, secrets and dangerous patterns.

### Parameter discovery (Nerve)

Finds hidden parameters in responses, compares the pairs and marks the ones
worth testing.

### Content discovery

Directory brute-forcing with wildcard calibration, sensitive-path heuristics and
export scrubbing.

### Mobile analysis

Android and iOS static analysis: APK decompilation, manifest and storage
inspection, Frida instrumentation and network monitoring.

### Decoder, Sequencer, Comparer

- **Decoder**: URL, Base64, HTML, hex, JWT and gzip transforms, plus a hex
  view for binary bodies
- **Sequencer**: entropy and randomness analysis of a session token
- **Comparer**: diffs two responses byte for byte or side by side

### Lua extensions

Script live traffic at 14 hook points: requests, responses, scan results, flow
capture, WebSocket messages, BAC signals, proxy errors and TLS handshake
failures. The sandbox is permission-gated, so a script reaches only what its
manifest declares.

### Synaps modules

Community scanner modules compiled to WebAssembly and run in a Wasmtime sandbox
with a 1 billion instruction fuel budget and a 16 MiB memory cap. Install one
with `hugin scanner install <name>`, or write your own against the guest SDK.

## Community or Pro

Community is free for personal and educational use. It covers the Proxy, the
in-band Scanner, Intruder, Repeater, Sequencer and Decoder, with no account and
no time limit.

Paid, client work needs a Pro licence. Pro is 10 EUR per month, prepaid, and
also covers the offensive and advanced tools:

- Race conditions (single-packet and last-byte sync)
- Broken access control audit: IDOR, cross-tenant reads, JWT escalation, mass
  assignment
- HTTP request smuggling: CL.TE, TE.CL, H2 downgrade, SmuggleHarvester
- Synaps modules and Lua extensions
- Encrypted real-time collaboration and multi-project workspaces
- The full 176-tool MCP surface

Pro time is prepaid, so nothing renews by itself. When it runs out, your data
stays and Community keeps working. [hugin.nu/pricing](https://hugin.nu/pricing) has the exact line.

## How Hugin compares

- [Free Burp Suite alternative](https://hugin.nu/compare/burp-suite-alternative):
  the full comparison, including where Burp is still ahead
- [Burp Community Edition](https://hugin.nu/compare/burp-community-edition): the
  free tier's scanner and Intruder gaps
- [OWASP ZAP alternative](https://hugin.nu/compare/owasp-zap-alternative): the
  open-source scanner against the native binary
- [Caido alternative](https://hugin.nu/compare/caido-alternative): a free proxy
  with the scanner built in
- [Free web vulnerability scanner](https://hugin.nu/compare/free-web-vulnerability-scanner):
  Hugin, ZAP and Burp when the scanner decides

## Students

GitHub Student Developer Pack holders get 12 months of Pro. GitHub has already
verified you, so there is nothing to upload. Claim it at
[hugin.nu/students](https://hugin.nu/students).

## Download

| Platform | Builds |
|----------|--------|
| macOS | Desktop app and CLI, Apple Silicon (aarch64) and Intel (x86_64) |
| Linux | Desktop (.deb) and CLI, x86_64 |
| Windows | CLI, x86_64 |

All binaries are Ed25519 signed. Verify at
[hugin.nu/verify](https://hugin.nu/verify).

## Privacy

Hugin sends no telemetry and no crash reports, and your traffic never leaves
the machine. Accounts are anonymous IDs with no email, no password and no recovery, so keep
the ID safe. Card payments go through Stripe, crypto through BTCPay Server
(Bitcoin and Monero), with no KYC.

## This repository

This is the community hub for Hugin. The application source is not hosted here.

Use it to:

- **Report bugs**: [open a bug report](../../issues/new?template=bug_report.yml)
- **Request features**: [open a feature request](../../issues/new?template=feature_request.yml)
- **Discuss**: [join discussions](../../discussions) for questions and
  community chat
- **Track releases**: [releases](../../releases) for changelogs and download
  links

## Links

- [hugin.nu](https://hugin.nu): website
- [docs.hugin.nu](https://docs.hugin.nu/docs/): documentation
- [hugin.nu/about](https://hugin.nu/about): why Hugin exists
- [X / Twitter](https://x.com/HuginCyber): @HuginCyber
- [LinkedIn](https://www.linkedin.com/company/hugin-cyber): Hugin Cyber
- [Dodu Security](https://dodu.se): the studio that builds and maintains Hugin,
  and does fixed-fee smart contract and web application audits

## License

This repository is the community hub. It holds documentation, issue templates,
discussion templates and scripts, but not the Hugin application source, which is
not hosted here.

The Hugin application is proprietary software. The Community tier is free to
use; the commercial-use licence is a flat EUR 10/month. See
[hugin.nu/pricing](https://hugin.nu/pricing) and the terms at
[hugin.nu/terms](https://hugin.nu/terms). Nothing in this repository grants a
licence to the Hugin application.
