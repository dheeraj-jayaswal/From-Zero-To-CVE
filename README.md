<div align="center">

# 🪪 From Zero To CVE
### Finding, Disclosing & Getting Credit for Vulnerabilities — the full process

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dheeraj%20Kumar%20Jayaswal-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/dheerajkumarjayaswal)
[![Location](https://img.shields.io/badge/Location-Dublin%2C%20Ireland-FF6B6B?style=for-the-badge&logo=googlemaps&logoColor=white)](https://github.com/dheeraj-jayaswal)
[![Experience](https://img.shields.io/badge/Experience-16%2B%20Years%20IT-2ECC71?style=for-the-badge)](https://linkedin.com/in/dheerajkumarjayaswal)
[![Cert](https://img.shields.io/badge/CEH--EC--Council%20Certified-darkgreen?style=for-the-badge)](https://linkedin.com/in/dheerajkumarjayaswal)

</div>

---

## 📌 What This Repository Actually Is

This is the process I actually run to take a vulnerability from *"I think I found something"* to a **published CVE with my name on the credit line** — and then to a CV line, a conference bio, and an interview answer. Written down step by step so it's repeatable.

It is deliberately a **methodology** repo: no weaponized exploit code, no specifics of unpatched bugs, no "farming" tricks. You bring the finding; this tells you exactly what to do with it — how to verify it honestly, prove it's novel, contact the vendor, route the CVE request to the right authority, and confirm the credit actually rendered.

> **Scope:** reusable process and templates only. No specific findings, researcher handles, or target names. Drop your own CVE IDs and advisory links into the templates once they're public.

---

## 🧭 How This Fits With My Other Repos

| Repository | What's in it |
|---|---|
| **[From-Zero-To-CVE](https://github.com/dheeraj-jayaswal/From-Zero-To-CVE)** *(this repo)* | My end-to-end playbook for taking a vulnerability from discovery to a published CVE with verified credit — CNA routing, responsible disclosure, GHSA/VulDB/MITRE CNA-LR submission walkthroughs, honest FACT/EVIDENCE grading, and copy-paste templates |
| [From-Dev-To-Attacker](https://github.com/dheeraj-jayaswal/From-Dev-To-Attacker) | My flagship field journal — 67 original write-ups on vulnerability patterns, written from a developer's lens, with enterprise domain-impact framing across Income Tax, Banking, Retail, E-commerce, Freight Logistics, and Education |
| [CICD-Goat-Vapt-Writeup](https://github.com/dheeraj-jayaswal/CICD-Goat-Vapt-Writeup) | Full VAPT writeup against OWASP CICD-Goat — 16 findings including CVE-2024-23897, mapped to the OWASP Top 10 CI/CD Security Risks, with PoCs and interview-ready summaries |
| [AppSec-From-The-Trenches](https://github.com/dheeraj-jayaswal/AppSec-From-The-Trenches) | Pentest tools & methodology reference — how I actually use Burp Suite, Nmap, Metasploit, Hydra, Hashcat, and more, plus my WAPT methodology |
| [API-From-The-Trenches](https://github.com/dheeraj-jayaswal/API-From-The-Trenches) | Deep-dive API security series — OWASP API Top 10 coverage, BOLA, JWT attacks, GraphQL testing, full methodology |
| [AI-LLM-From-The-Trenches](https://github.com/dheeraj-jayaswal/AI-LLM-From-The-Trenches) | LLM & agentic-AI security series — OWASP LLM/ASI risks (prompt injection, tool-abuse, RAG poisoning, the lethal trifecta) with runnable offline labs, a run_all harness, and CI |
| [Cloud-From-The-Trenches](https://github.com/dheeraj-jayaswal/Cloud-From-The-Trenches) | Cloud security series — IAM privilege-escalation, SSRF-to-metadata, Kubernetes/registry, cross-account trust, IaC & governance — with runnable offline labs and an optional LocalStack tier |
| [Mobile-From-The-Trenches](https://github.com/dheeraj-jayaswal/Mobile-From-The-Trenches) | Mobile (Android/iOS) security series — storage, pinning, IPC, biometrics, reversing, deep-links, overlays, backup/sync — with runnable offline labs and an optional MobSF/Frida tier |
| [DarkWeb-From-The-Trenches](https://github.com/dheeraj-jayaswal/DarkWeb-From-The-Trenches) | Threat intelligence & dark web OSINT methodology — credential leak monitoring, ransomware tracking, pre-engagement TI |
| [Bug-Bounty-Hunting-Companion](https://github.com/dheeraj-jayaswal/Bug-Bounty-Hunting-Companion) | Real, publicly-disclosed bug bounty reports broken into reproducible checklists |
| [Pentest-Engagement-Playbook](https://github.com/dheeraj-jayaswal/Pentest-Engagement-Playbook) | Consultant-grade scoping, ROE, severity rationale, and executive reporting templates — the client-facing operational playbook behind an engagement |
| [From-Pentester-To-Red-Teamer](https://github.com/dheeraj-jayaswal/From-Pentester-To-Red-Teamer) | My structured 24-month roadmap for transitioning from Web/API pentesting into Red Teaming — phases, labs, certifications, and progress tracked openly as I work through it |
| [.pcap-Arsenal](https://github.com/dheeraj-jayaswal/.pcap-Arsenal) | Packet captures organized by protocol, for Web/API/Network-layer analysis and learning |

---

## 🗺️ The Pipeline

```
 01 TARGET          02 FIND & VERIFY        03 DEDUP           04 ROUTE
 pick authorized ─► reproduce safely,  ─►  OSV / GHSA /   ─►  vendor-CNA? GHSA?
 code / scope       grade evidence          NVD novelty        coordinator? CNA-LR?
                                                                     │
 09 PUBLICIZE   ◄── 08 EVIDENCE PKG  ◄── 07 GET CREDIT  ◄── 06 SUBMIT ◄── 05 DISCLOSE
 LinkedIn / CV      dated, hashed         verify it            fill the      vendor-first,
 / interview        archive               rendered             form          coordinated
```

---

## 📘 The Playbook

| # | Doc | What it covers |
|---|-----|----------------|
| 00 | [Fundamentals](docs/00-fundamentals.md) | The CVE/CNA model, why a CVE isn't "yours," the `credits` field, key terms (RESERVED, RBP, ADP) |
| 01 | [Target selection](docs/01-target-selection.md) | Where legitimate first CVEs come from, by category, with dedup sources and the authorization line |
| 02 | [Find & verify](docs/02-find-and-verify.md) | The thesis → source → sink → sandbox loop, and the EVIDENCE grading scale |
| 03 | [Dedup & novelty](docs/03-dedup-and-novelty.md) | Proving it's new before you spend anyone's time |
| 04 | [CNA routing & scope](docs/04-cna-routing-and-scope.md) | The decision table: who assigns your CVE, and what even qualifies |
| 05 | [Responsible disclosure](docs/05-responsible-disclosure.md) | Vendor-first contact, embargo windows, what never goes in a public issue |
| 06 | [Submission walkthroughs](docs/06-submission-walkthroughs.md) | Step-by-step: GitHub GHSA, VulDB, MITRE CNA-LR |
| 07 | [Getting & verifying credit](docs/07-getting-and-verifying-credit.md) | How credit renders, the propagation gap nobody warns you about, consistent identity |
| 08 | [Evidence package](docs/08-evidence-package.md) | What to keep, dated and hashed, so you can prove authorship later |
| 09 | [After publication](docs/09-after-publication.md) | LinkedIn sequence, CV framing, interview prep |
| 10 | [PoC registries](docs/10-poc-registries.md) | Parallel credit: Exploit-DB, Metasploit, Nuclei — and why KEV is *not* a credit path |
| 11 | [Pitfalls & ethics](docs/11-pitfalls-and-ethics.md) | CVE farming, dispute risk, false "vendor contacted" attestations, unclaimable IDs |

### 🧩 Templates

Copy-paste-ready, in [`templates/`](templates/):

| Template | Use |
|---|---|
| [vulnerability-report.md](templates/vulnerability-report.md) | The master finding write-up that feeds every other step |
| [advisory.md](templates/advisory.md) | Public advisory / GHSA body |
| [cvss-v4-worksheet.md](templates/cvss-v4-worksheet.md) | Score CVSS v4.0 and record your reasoning per metric |
| [disclosure-email.md](templates/disclosure-email.md) | First private contact to the vendor |
| [evidence-package-checklist.md](templates/evidence-package-checklist.md) | Assemble a dated, hashed authorship record |
| [linkedin-post.md](templates/linkedin-post.md) | Post the disclosure without over-claiming |
| [resume-bullets.md](templates/resume-bullets.md) | Put CVEs on a CV, precise about your role |

---

## 🧪 Two Grading Scales, Kept Separate

A sloppy CVE submission wastes a volunteer CNA's time and can get you rate-limited or disputed, so this repo keeps two scales distinct throughout:

- **FACT: Verified / Likely / Unverified** — for every external claim (a CVSS version, a CNA's scope, a form field). *Verified* = confirmed in a primary source this session.
- **EVIDENCE: VERIFIED / STRONG SIGNAL / WEAK SIGNAL / THEORETICAL** — for your *finding*. *VERIFIED* = reproduced safely with demonstrable impact.

A CVE record can be perfectly real (FACT: Verified) while the finding behind your submission is only STRONG SIGNAL. Say so — CNAs notice.

## 🛡️ Guardrails (non-negotiable)

- **Every "vendor contacted" stays truthful** — a real, dated, private-first contact. No box-ticking.
- **Verified-where-feasible before filing, honest EVIDENCE grades, no padding.**
- **Only authorized targets for anything live.** Open-source code review needs no engagement; web apps, cloud tenants, AD, mobile backends need scoped authorization.
- **Never paste a working exploit string into a public issue on an unpatched bug.** Private channel first; public PoC only after the fix ships or the window lawfully expires.

---

> **Program facts verified 2026-12-30** — CVE Record Format schema **v5.1.1** · CNA Operational Rules **v4.2.0** (eff. 2026-08-25) · CVSS **v4.0** · CWE **v5.0 / Schema 8.0** · MITRE CNA-LR form refreshed **May 2026**. Re-verify before relying on any of these in a client deliverable — editions move. Primary sources are cited inline in each doc.

---

## 🧠 Testing Philosophy

> *"A CVE is a tracking number, not a trophy. The value isn't the number — it's having found a real, novel weakness in real code, verified it honestly, and run a clean disclosure. Everything downstream is a consequence of doing that properly, not a reason to cut corners."*

Three VERIFIED, cleanly-disclosed, real-impact CVEs beat thirty thin ones — and an experienced interviewer will always tell the difference.

---

## 👤 About Me

- 👤 **Name** — Dheeraj Kumar Jayaswal
- 🌍 **Location** — Dublin, County Dublin, Ireland
- 💼 **Role** — Principal Penetration Testing Consultant | VikingCloud (previously Technology Lead – Offensive Security, Infosys Limited)
- 🎯 **Primary Focus** — Web Application & API Security — Offensive Security Consulting
- 🏆 **Experience** — 16+ Years in IT | 10+ Years in Offensive Security
- 🔎 **Edge** — Started as a full-stack developer (ASP.NET / SQL Server) — I think like a developer and attack like a hacker
- 🏢 **Domains** — Income Tax · Banking · Retail · E-commerce · Freight Logistics · Education
- 📝 **Sharing** — Enterprise pentest field notes, methodology, and practical write-ups from real-world engagements

---

## 🏅 Certifications

| Certification | Issuer | Status |
|---|---|---|
| Certified Ethical Hacker (CEH) | EC-Council | ✅ 2021 |
| AWS Certified Solutions Architect – Associate | Amazon Web Services | ✅ 2022 |
| AWS Certified Cloud Practitioner | Amazon Web Services | ✅ 2022 |
| Executive Certificate in Cyber Security | IIT Kanpur | ✅ 2026 |
| OSWE — OffSec Web Expert (OSCE3 track) | OffSec | ✅ 2026 |
| OSEP — OffSec Experienced Penetration Tester | OffSec | ✅ 2026 |
| CRTP — Certified Red Team Professional | Altered Security | ✅ 2026 |
| CRTL — Certified Red Team Lead | Zero-Point Security (Fortra) | ✅ 2026 |
| CRTO — Certified Red Team Operator | Zero-Point Security (Fortra) | ✅ 2026 |

**Future direction — Red Teaming:** OSCP · OSED · CRTE (→ OSCE3)

---

## 📄 License

[![License](https://img.shields.io/badge/license-CC%20BY%204.0-blue)](LICENSE.md)
[![Last Commit](https://img.shields.io/github/last-commit/dheeraj-jayaswal/From-Zero-To-CVE)](https://github.com/dheeraj-jayaswal/From-Zero-To-CVE/commits/main)

⭐ If this helped you, consider starring the repo — it helps others find it too.

---

## 🤝 Connect

[LinkedIn](https://linkedin.com/in/dheerajkumarjayaswal) — open to consulting, collaboration, and security discussions.

---

<div align="center">

*Security is not a product. It is a mindset built one vulnerability at a time.*

**#CVE #VulnerabilityResearch #ResponsibleDisclosure #OffensiveSecurity #AppSec**

</div>
