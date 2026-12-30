# 08 — Evidence package

Your proof of authorship, integrity, and good conduct — assembled as you go, not reconstructed afterwards. It's what lets you prove *you* found it, *when*, and that you behaved responsibly. Also your interview exhibit.

## Why bother

- **Authorship disputes.** Two researchers occasionally converge on the same bug. A dated, hashed record settles who had it when.
- **Credit that didn't propagate.** Per [07](07-getting-and-verifying-credit.md), NVD may not carry your name. Your package *is* the durable attribution.
- **Good-faith proof.** If anyone ever questions your conduct, your dated disclosure trail shows vendor-first, responsible behaviour.
- **Interview exhibit.** "Walk me through a CVE you found" is answered best by opening a clean, organised package.

## Folder layout (one per finding)

```
CVE-REQUEST_<product>_<short-slug>/
├── 00_summary.md            # the one-pager: what, where, impact, EVIDENCE grade, status
├── 01_finding/
│   ├── report.md            # the full vulnerability report (from the template)
│   ├── poc/                 # minimal reproduction script(s) — NOT weaponized
│   └── captured_output/     # deterministic proof: requests/responses, sentinel hits, exit codes
├── 02_novelty/
│   └── dedup.md             # dated OSV/GHSA/NVD queries + results + links
├── 03_disclosure/
│   ├── timeline.md          # every contact, dated
│   └── correspondence/      # saved emails/messages (redact nothing of your own)
├── 04_submission/
│   └── submission.md        # route, form contents, request/tracking ID (e.g. CAN-YYYY-…)
├── 05_credit/
│   ├── credit_rendered.md   # where it shows, with dated screenshots
│   └── screenshots/
└── SHA256SUMS               # integrity manifest (see below)
```

## Timestamping and integrity

You want to prove a file existed, unchanged, as of a date.

- **Hash everything.** Generate a manifest:
  ```bash
  # from inside the finding folder
  find . -type f ! -name SHA256SUMS -print0 | sort -z \
    | xargs -0 sha256sum > SHA256SUMS
  # verify later:
  sha256sum -c SHA256SUMS
  ```
- **Anchor the date.** Options, strongest first:
  - Your dated disclosure email to the vendor (a third party holds a copy with a timestamp) — the most natural anchor.
  - A commit to a private repo (git's commit timestamps + content hashes).
  - An RFC-3161 trusted timestamp or a transparency-log/OTS anchor over `SHA256SUMS` if you want cryptographic proof independent of any vendor.
- **Keep originals immutable.** Don't edit captured output after the fact. If you must annotate, add a separate notes file; never overwrite the evidence.

## What NOT to put in it (or anywhere public)

- **Weaponized exploit code.** The package holds a *minimal PoC that demonstrates the boundary crossing*, not a turn-key weapon. If your repro is inherently dangerous, keep it private and describe the mechanism rather than shipping the payload.
- **Real/sensitive data.** Use the sentinel/canary from [02](02-find-and-verify.md). No customer data, no real secrets, no PII.
- **Anything from an unauthorized target.** If it's live and not yours and not in scope, it shouldn't exist in your package at all.

## The one-pager (`00_summary.md`)

Keep it current; it's the first thing you (or an interviewer) read:

```markdown
# <Product> <version> — <weakness> (<CWE-id>)
- Status: RESERVED | PUBLISHED | REJECTED  → CVE-YYYY-NNNNN
- Route: GHSA | VulDB | MITRE CNA-LR | vendor CNA
- EVIDENCE: VERIFIED | STRONG SIGNAL | ...
- CVSS v4.0: <vector>  (<score>)  — reasoning in report.md
- Impact (demonstrated): <one line>
- Disclosure: contacted <date>, <reply/none>, published <date>
- Credit renders at: <authoritative URL>; NVD propagation: yes/no
- Evidence integrity: SHA256SUMS anchored via <email dated / git / RFC-3161>
```

## Retention

Keep packages indefinitely — they're small and they're your professional record. Back them up. When a CVE publishes, update `00_summary.md` and `05_credit/` and re-run the hash manifest (keep the old one too; the history is part of the proof).

Next: [09 — After publication](09-after-publication.md).
