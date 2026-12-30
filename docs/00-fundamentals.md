# 00 — Fundamentals

Before you request anything, internalise the model. Most first-timer mistakes come from a wrong mental picture of what a CVE *is* and who controls it.

## A CVE is a tracking number, not a trophy you own

A CVE identifier (`CVE-YYYY-NNNNN`) is a unique label for one vulnerability in one product. It is issued by a **CNA** (CVE Numbering Authority) and published as a **CVE Record** in the CVE List. That record describes the flaw; it does not belong to the person who found it.

**A CVE is never registered "in your name."** Your attribution lives in the record's `credits` container — a typed list of who found, reported, or helped fix the issue. That is the whole of your formal link to the CVE. Internalise this: you are not "getting a CVE," you are getting a vulnerability documented and getting *credited* on it.

> FACT: Verified (2026-12-30) — The CVE Record Format defines an optional `credits` array with typed roles (e.g. `finder`, `reporter`, `analyst`, `remediation developer`). Current schema version is **5.1.1**; individual records carry a `dataversion` of `5.0` or `5.1`. Source: cve.org — CVE Services / "Current Version of CVE Record Format Schema"; CVEProject/cve-schema (GitHub).

## The federated model (who can actually assign)

```
                 CVE Board  (governance/policy)
                      │
            MITRE TL-Root ────────────── CISA ICS TL-Root
            │        │                         │
        CNA-LR     ~400 CNAs                CISA ICS CNA-LR
        (MITRE)   (vendors, coordinators,  (ICS / medical devices)
                   OSS programs, CERTs)
```

- **CNA** — authorised to assign CVE IDs *within a defined scope* (its own products, or, for a coordinator, a sector/geography/ecosystem). Examples: Microsoft (its products), GitHub (OSS via GHSA), VulDB (broad coordinator scope), a national CERT.
- **CNA-LR (CNA of Last Resort)** — assigns when no other CNA covers the product. MITRE's is the global last resort; CISA's covers ICS/medical devices.
- **Root / Top-Level Root** — govern and onboard the CNAs beneath them.
- **ADP (Authorized Data Publisher)** — enriches existing records (adds CVSS, CWE, references) without assigning IDs. NVD and CISA act as ADPs; VulDB is also an ADP.

> FACT: Verified (2026-12-30) — CNA Operational Rules **v4.2.0**, approved 2026-08-20, effective 2026-08-25 (v4.2.1 also published). Source: cve.org — CNA_Rules_v4.2.0.pdf / v4.2.1.pdf.

**Why this matters for you:** the *same finding* goes to a different place depending on the product. Full routing is in [04-cna-routing-and-scope](04-cna-routing-and-scope.md). The short version: vendor's own CNA if it has one → GitHub if it's OSS on GitHub → a coordinator CNA → MITRE CNA-LR as the genuine last resort.

## CVE ID states (and the one that trips people up)

| State | Meaning |
|-------|---------|
| **RESERVED** | ID allocated to a CNA, details not yet public. Normal pre-disclosure state. |
| **PUBLISHED** | Record populated and public on the CVE List. |
| **REJECTED** | Determined not to be a valid/unique vulnerability. |
| **RESERVED-but-Public (RBP)** | An ID referenced publicly (in a vendor advisory, a commit, a blog) while its CVE Record is still empty/RESERVED. |

**RBP is not an opportunity.** You cannot "claim" or "adopt" an unclaimed-looking RESERVED ID you saw referenced somewhere. Only the owning CNA can populate it. If you find a public reference to an ID with no record, the correct action is to report it via MITRE's **RBP reporting form**, not to attach your finding to it.

> FACT: Verified (2026-12-30) — MITRE CNA-LR provides a dedicated "report an RBP (Reserved But Public) CVE ID" form. Source: mitre.github.io/mitre-cve-roles/rbp/.

## Reservation ≠ publication ≠ disclosure

Three separate events, often conflated:

1. **Reservation** — an ID is set aside. Nothing is public.
2. **Publication** — the CVE Record goes live on the CVE List.
3. **Public disclosure** — the vulnerability details become publicly known (your advisory, the vendor's release notes, a blog).

A CNA reserving or even publishing an ID does **not** by itself make the vulnerability public, and you should coordinate the *disclosure* timing with the vendor regardless of what state the ID is in. See [05-responsible-disclosure](05-responsible-disclosure.md).

## Terms you'll meet

- **PoC** — proof of concept. The minimal demonstration that the bug is real. Not the same as a weaponized exploit.
- **CWE** — Common Weakness Enumeration; the *class* of bug (e.g. CWE-89 SQL injection). Current list is **v5.0 / Schema 8.0** (FACT: Verified 2026-12-30, cwe.mitre.org news 2026-10-28).
- **CVSS** — Common Vulnerability Scoring System; the *severity* vector. Current is **v4.0** (FACT: Verified 2026-12-30, FIRST). Covered in the [worksheet template](../templates/cvss-v4-worksheet.md).
- **CVD** — Coordinated Vulnerability Disclosure; the process of disclosing in coordination with the vendor.
- **GHSA** — GitHub Security Advisory; GitHub's advisory object, which can carry a CVE.
- **KEV** — CISA's Known Exploited Vulnerabilities catalog. Important for defenders; **not a credit path** for researchers (see [10-poc-registries](10-poc-registries.md)).

## The mental model to carry forward

> You are not buying a trophy. You are documenting a real weakness, in the right place, with honest evidence, and getting your name recorded as the person who found it. Everything downstream — CV line, conference bio, interview story — is a *consequence* of having done that cleanly, not the goal that justifies cutting corners.

Next: [01 — Target selection](01-target-selection.md).
