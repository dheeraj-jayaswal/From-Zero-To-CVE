# From-Zero-To-CVE

**A practitioner's playbook for taking a vulnerability from "I think I found something" to a published CVE with your name on the credit line — and then to your CV, a conference bio, and an interview answer.**

This is the process I actually run, written down step by step so it is repeatable. It is deliberately a *methodology* repo: no weaponized exploit code, no specifics of unpatched bugs, no "farming" tricks. You bring the finding; this tells you exactly what to do with it.

> **Scope of this repo.** Reusable process and templates only. It does not contain my specific submissions, researcher handles, or target names. Drop your own CVE IDs and advisory links into the templates once they are public.

---

## The one-paragraph version

Find a real bug in code you are *authorized* to look at (open-source review needs no engagement; anything live needs scoped authorization). Reproduce it safely and grade your evidence honestly. Check it is genuinely novel against OSV / GHSA / NVD. Contact the vendor first, in good faith. Then route the CVE request to the right authority — the vendor's own CNA, GitHub (GHSA), a coordinator CNA like VulDB, or MITRE's CNA of Last Resort — supplying a clean report and a CVSS v4.0 vector you can defend. When the record publishes, your name goes in the `credits` field (a CVE is *not* registered "to" you — more on that in [00-fundamentals](docs/00-fundamentals.md)). Verify the credit rendered, archive your evidence, then disclose publicly and put it on your CV.

---

## The pipeline

```
 01 TARGET          02 FIND & VERIFY        03 DEDUP           04 ROUTE
 pick authorized ─► reproduce safely,  ─►  OSV / GHSA /   ─►  vendor-CNA? GHSA?
 code / scope       grade evidence          NVD novelty        coordinator? CNA-LR?
                                                                     │
 09 PUBLICIZE   ◄── 08 EVIDENCE PKG  ◄── 07 GET CREDIT  ◄── 06 SUBMIT ◄── 05 DISCLOSE
 LinkedIn / CV      dated, hashed         verify it            fill the      vendor-first,
 / interview        archive               rendered             form          coordinated
```

## Table of contents

| # | Doc | What it covers |
|---|-----|----------------|
| 00 | [Fundamentals](docs/00-fundamentals.md) | The CVE/CNA model, why a CVE isn't "yours," the `credits` field, key terms (RESERVED, RBP, ADP) |
| 01 | [Target selection](docs/01-target-selection.md) | Where legitimate first CVEs come from, by category, with dedup sources and the authorization line |
| 02 | [Find & verify](docs/02-find-and-verify.md) | The thesis → source → sink → sandbox loop, and the EVIDENCE grading scale |
| 03 | [Dedup & novelty](docs/03-dedup-and-novelty.md) | Proving it is new before you spend anyone's time |
| 04 | [CNA routing & scope](docs/04-cna-routing-and-scope.md) | The decision table: who assigns your CVE, and what even qualifies |
| 05 | [Responsible disclosure](docs/05-responsible-disclosure.md) | Vendor-first contact, embargo windows, what never goes in a public issue |
| 06 | [Submission walkthroughs](docs/06-submission-walkthroughs.md) | Step-by-step: GitHub GHSA, VulDB, MITRE CNA-LR |
| 07 | [Getting & verifying credit](docs/07-getting-and-verifying-credit.md) | How credit renders, the propagation gap nobody warns you about, consistent identity |
| 08 | [Evidence package](docs/08-evidence-package.md) | What to keep, dated and hashed, so you can prove authorship later |
| 09 | [After publication](docs/09-after-publication.md) | LinkedIn sequence, CV framing, interview prep |
| 10 | [PoC registries](docs/10-poc-registries.md) | Parallel credit: Exploit-DB, Metasploit, Nuclei — and why KEV is not a credit path |
| 11 | [Pitfalls & ethics](docs/11-pitfalls-and-ethics.md) | CVE farming, dispute risk, false "vendor contacted" attestations, unclaimable IDs |

### Templates

Copy-paste-ready, in [`templates/`](templates/): [vulnerability report](templates/vulnerability-report.md) · [advisory](templates/advisory.md) · [CVSS v4.0 worksheet](templates/cvss-v4-worksheet.md) · [disclosure email](templates/disclosure-email.md) · [evidence-package checklist](templates/evidence-package-checklist.md) · [LinkedIn post](templates/linkedin-post.md) · [résumé bullets](templates/resume-bullets.md)

---

## Two grading scales, kept separate

This repo uses the same discipline as the rest of my work, and it matters doubly here because a sloppy CVE submission wastes a volunteer CNA's time and can get you rate-limited or disputed.

- **FACT: Verified / Likely / Unverified** — for every external claim (a CVSS version, a CNA's scope, a form field). "Verified" means confirmed in a primary source *this session*.
- **EVIDENCE: VERIFIED / STRONG SIGNAL / WEAK SIGNAL / THEORETICAL** — for your *finding*. VERIFIED means you reproduced it safely with demonstrable impact. Do not upgrade a finding's confidence without justification, and never submit a THEORETICAL finding as if it were reproduced.

A CVE record can be perfectly real (FACT: Verified) while the finding behind *your* submission is only STRONG SIGNAL. Say so. CNAs notice.

## Guardrails (non-negotiable)

These travel with every finding, unchanged:

- **Every "vendor contacted" stays truthful** — a real, dated, private-first contact. No reply is required to proceed later, but the contact must be genuine. No box-ticking.
- **Verified-where-feasible before filing, honest EVIDENCE grades, no padding.**
- **Only authorized targets for anything live.** Open-source code review is fair game with no engagement needed. Web apps, cloud tenants, AD, mobile backends — those need scoped authorization.
- **Never paste a working exploit string into a public issue on an unpatched bug.** Private channel first; public PoC after the fix ships or the window lawfully expires.

---

### Facts verified for this repo on 2026-12-30

CVE Record Format schema **v5.1.1** · CNA Operational Rules **v4.2.0** (eff. 2026-08-25) · CVSS **v4.0** · CWE **v5.0 / Schema 8.0** (2026-10-28) · MITRE CNA-LR form refreshed **May 2026**. Re-verify before you rely on any of these in a client deliverable — editions move. Primary sources are cited inline in each doc.

*Part of my From-The-Trenches series. Field notes from enterprise offensive-security work — authorized engagements, defined scope.*
