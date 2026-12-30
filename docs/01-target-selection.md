# 01 — Target selection

The single most important decision, because it determines both whether a CVE is *possible* and whether you are *authorized*. Get this right and the rest is paperwork.

## The authorization line (read this first)

- **Open-source code review needs no engagement.** Reading public source, building it locally, and testing *your own* instance is fair game. This is where almost every clean first CVE comes from.
- **Anything live and not yours needs scoped authorization.** Production web apps, SaaS tenants, cloud accounts, Active Directory, mobile backends — you need written, scoped permission (a pentest SOW, a bug-bounty program's rules, a VDP). A public repo being readable is *not* permission to attack a hosted instance of it.
- **A bug-bounty / VDP scope is authorization only for what it names.** Stay inside it. "In scope" on the asset list is the line, not your judgement of what's "basically the same system."

If you cannot point to either "I'm reviewing open source and testing my own build" or "here is my scoped authorization," stop. There is no CVE worth a CFAA/Computer-Misuse-Act problem.

## Where first CVEs actually come from

Ranked by realistic effort-to-reward for someone building a portfolio. All assume you review/run the code yourself.

| Category | Typical bug classes | Why it's tractable | Dedup source | Likely route |
|----------|--------------------|--------------------|--------------|--------------|
| **Small/mid OSS web apps & plugins** (PHP/Node/Python CMS plugins, admin panels) | SQLi (CWE-89), XSS (CWE-79), auth bypass (CWE-287), IDOR (CWE-639), CSRF (CWE-352) | Huge surface, uneven code quality, source is right there | OSV, GHSA, NVD keyword, WPScan (for WP) | GHSA or coordinator CNA |
| **Libraries / packages** (npm, PyPI, Go, crates, Maven) | Prototype pollution, path traversal (CWE-22), ReDoS (CWE-1333), deserialization (CWE-502), command injection (CWE-78) | Clear source→sink, easy to unit-test the PoC | OSV (best coverage here), GHSA | GHSA (if on GitHub) |
| **Standalone / desktop & CLI apps** (open source) | Local file parsing overflows, insecure update, privilege issues | Offline, fully in your control | NVD, vendor advisories | vendor CNA or MITRE CNA-LR |
| **IoT / router / firmware** (open or extractable) | Command injection in web UIs, hardcoded creds (CWE-798), auth bypass | High density; many vendors have no CNA | NVD, Exploit-DB | MITRE CNA-LR (often) |
| **AI/ML tooling & agent frameworks** (OSS) | Prompt-injection-to-tool-abuse, SSRF (CWE-918) in loaders, deserialization in model loading, path traversal in artifact handling | New, fast-moving, under-reviewed; *traditional* bug classes dominate the CVE-worthy ones | OSV, GHSA | GHSA |
| **CI/CD & infra-as-code tooling** (OSS) | Command injection via untrusted input, secret exposure, SSRF, privilege escalation in runners | Security-relevant by construction | GHSA, OSV | GHSA or vendor CNA |

**Note on AI/ML:** the model-behaviour issues (jailbreaks, hallucinations, unsafe outputs) are generally **not** CVE-eligible — they are not software flaws in the CNA sense. What *is* CVE-eligible is the ordinary software vulnerability in the *surrounding system*: the SSRF in the document loader, the deserialization in the checkpoint loader, the path traversal in the artifact cache, the command injection in the agent's shell tool. Hunt those. (Covered more in the agentic-security notes elsewhere in my repos.)

## What makes a finding CVE-worthy

A CVE requires a **vulnerability**: a weakness that violates a security policy / crosses a trust or privilege boundary, in a **specific product and version(s)**, that the *maintainer would consider a defect*. Quick filters:

- **Is there a security impact crossing a boundary?** Confidentiality, integrity, or availability of something the attacker shouldn't reach. "Ugly code" is not a CVE. "Unauthenticated user reads other users' records" is.
- **Is it in default/reasonable configuration?** A bug that only triggers under a self-inflicted insecure config is usually disputed or rejected. Note the config honestly.
- **Is it the product's responsibility, not the operator's?** "Admin can run admin actions" is not a vuln. "Non-admin can run admin actions" is.
- **Does it have an identifiable affected version range?** You will need this for the record.

If you can't answer those, you don't yet have a finding — you have a lead. Go to [02-find-and-verify](02-find-and-verify.md).

## A note on volume and reputation

Coordinator CNAs track submitter quality. A handful of clean, VERIFIED, well-documented findings builds a reputation that gets your future submissions moderated faster. A flood of thin THEORETICAL submissions does the opposite and can get you rate-limited or your prior records scrutinised. Quality compounds; volume for its own sake backfires. More in [11-pitfalls-and-ethics](11-pitfalls-and-ethics.md).

Next: [02 — Find & verify](02-find-and-verify.md).
