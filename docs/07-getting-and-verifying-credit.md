# 07 — Getting & verifying credit

The part everyone assumes is automatic. It isn't. This doc covers how credit is *supposed* to render, the propagation gap that drops it downstream, and how to make your attribution durable and findable.

## How you learn a CVE was assigned

Depends on the route:

- **GitHub GHSA** — email/web notification when the maintainer credits you (you must **accept**), and again when the advisory publishes. The CVE ID appears on the advisory once GitHub assigns it. Your credited advisories show on your GitHub profile.
- **VulDB** — the assignment shows in your VulDB profile/"cockpit"; the entry gets its CVE ID and discloses per the embargo.
- **MITRE CNA-LR** — email to your (safe-sendered) address; the record appears on the CVE List after you file the publication notice.

Set a reminder to check — notifications land in spam, and a RESERVED record can sit for weeks before it's populated.

## Where your name is supposed to appear

The `credits` container in the **CVE Record** (schema v5.x), with a typed role. Downstream, that *should* flow to NVD, the GitHub Advisory Database, CIRCL, OpenCVE, and the various aggregators that mirror the CVE List.

## The propagation gap nobody warns you about

Here is the honest nuance, and it changes what "getting credit" realistically means:

> **Many CNAs — including GitHub and Microsoft — do not emit the `credits` field into the machine-readable CVE-JSON or OSV records at all, and NVD's API 2.0 schema has no credits field. So credit shown on a GHSA page or in a vendor advisory frequently does *not* survive into the NVD entry or the OSV export.**

> FACT: Verified (2026-12-30) — Public-API census (A. M. Syed, oss-security, 26 Aug 2026): of 4,889 CVE records in a two-week window, 2,294 (46.9%) carried `credits`; GitHub 0/570, Microsoft 0/438. 238 GitHub-assigned records whose GHSA page publicly credited someone carried `credits` in neither the CVE JSON nor the OSV export; 43 credit-bearing records traced into NVD API 2.0 arrived with credits gone. `credits` is an *optional* field, so a CNA leaving it empty is behaving within spec. Source: openwall.com/lists/oss-security/2026/08/27/1; seclists.org/oss-sec/2026/q3/597.

**What this means for you, practically:**

- Your credit is reliably visible **where the assigning authority renders it**: the GHSA page (and your GitHub profile), the VulDB entry/profile, a vendor advisory.
- It is **not guaranteed** to appear on the NVD entry or in OSV JSON. Don't promise an employer "it's on NVD under my name" unless you've checked the specific record and it's there.
- So: **keep your own receipts** (the GHSA URL, the VulDB entry, the vendor advisory, your dated evidence package) as the canonical proof of authorship. The CVE ID + the advisory link that shows your credit is the thing you cite — not the NVD page.

## Verify the credit actually rendered

Don't assume. For each assigned CVE:

1. **Open the source-of-truth page** (GHSA / VulDB entry / vendor advisory) and confirm your name/handle + role is shown.
2. **Open the NVD and CVE.org record** and note whether credit is present there (often it isn't — that's expected, not an error).
3. **Screenshot all of it, dated.** Into the [evidence package](08-evidence-package.md).
4. **If credit is wrong or missing where it should render** (e.g. GHSA creator forgot to add you, or you didn't accept the invite): contact the assigning CNA / advisory creator. For GHSA, only the advisory creator can fix credit — ask them, don't contact GitHub Support.

## Consistent identity (do this once, early)

Credit is only useful if it's *findable* and *attributable to you*. Before you submit your first CVE:

- **Pick one researcher identity** — a handle and/or your real name — and use it everywhere: GitHub, VulDB, advisories, Exploit-DB, your CV, LinkedIn.
- **Decide real-name vs handle** deliberately. Real name is cleaner for a CV/consulting profile; a handle is fine if you keep it consistent and link it to you publicly somewhere. Mixing them fragments your record.
- **Keep a master list** (private) mapping each CVE ID → route → advisory URL → the identity credited → evidence-package path. This becomes your CV source and your interview cheat-sheet.

## The durable artifact

At the end of this step you should have, per CVE:

- the **CVE ID**,
- the **authoritative advisory URL** that shows your credit,
- a dated **screenshot** of the credit as rendered,
- a note on whether it propagated to NVD/OSV,
- the link into your evidence package.

That bundle — not a bare CVE number — is what you put in front of an employer. Next: [08 — Evidence package](08-evidence-package.md).
