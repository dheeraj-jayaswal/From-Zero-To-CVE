<!--
Evidence-package checklist. Tick as you go, not at the end. One package per finding.
See docs/08-evidence-package.md for the folder layout and hashing commands.
-->

# Evidence Package Checklist — <Product> <slug>

## Finding
- [ ] `00_summary.md` one-pager created and kept current
- [ ] Full `report.md` (from vulnerability-report template)
- [ ] Minimal PoC saved (NOT weaponized; sentinel/canary, no real data)
- [ ] Deterministic captured output (request/response, sentinel hit, exit codes)
- [ ] EVIDENCE grade recorded honestly (and, if not VERIFIED, the gap stated)

## Novelty
- [ ] `dedup.md`: dated OSV / GHSA / NVD / CVE List / vendor-channel queries + results + links
- [ ] Conclusion recorded: novel / known-untracked / duplicate / distinct-variant

## Disclosure
- [ ] `timeline.md`: every contact dated
- [ ] Correspondence saved (first email = your "vendor contacted" proof)
- [ ] Proposed timeline stated in the first email

## Submission
- [ ] Route recorded (GHSA / VulDB / MITRE CNA-LR / vendor CNA)
- [ ] Form contents / submission copy saved
- [ ] Request or tracking ID saved (e.g. CAN-YYYY-NNNNNNN)
- [ ] CVSS v4.0 worksheet included

## Credit
- [ ] Authoritative advisory URL recorded (the page that shows your credit)
- [ ] Credit-as-rendered screenshot, dated
- [ ] NVD/OSV propagation checked and noted (yes/no — often no; that's expected)
- [ ] Accepted the credit invite (GHSA) / confirmed in VulDB cockpit

## Integrity
- [ ] `SHA256SUMS` manifest generated:
      `find . -type f ! -name SHA256SUMS -print0 | sort -z | xargs -0 sha256sum > SHA256SUMS`
- [ ] Date anchored (dated disclosure email / private git commit / RFC-3161 timestamp)
- [ ] Originals left immutable (annotations in a separate notes file only)
- [ ] Package backed up

## Hygiene (nothing that shouldn't be here)
- [ ] No weaponized exploit code
- [ ] No real/sensitive data or PII
- [ ] Nothing from an unauthorized or out-of-scope target
