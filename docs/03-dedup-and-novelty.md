# 03 — Dedup & novelty

Proving your finding is new, *before* you spend a vendor's and a CNA's time on it. A duplicate submission is the fastest way to a rejection and a dinged reputation. Do this properly and you also arm yourself against the "that's already known" brush-off.

## Why it matters

A CNA will reject (or the vendor will wave off) anything already covered by an existing CVE or a known public report. Worse, a "me-too" that *reopens* an existing CVE's issue — same root cause, same component — usually belongs on the existing record, not a new one. Knowing which case you're in changes your entire route.

## The novelty checklist

Run all of these. Record the queries and results (dated) in your evidence package — "I checked" is worthless without the receipts.

1. **OSV.dev** — best coverage for package/library ecosystems (npm, PyPI, Go, crates, Maven, etc.). Query by package name and by the sink/behaviour. Check affected ranges: your version might sit outside a known advisory's range, which *is* a finding.
2. **GitHub Advisory Database** (`github.com/advisories`) — search by package, by repo, by keyword. Also check the repo's own **Security** tab for draft/closed advisories and its closed security issues.
3. **NVD** (`nvd.nist.gov`) — keyword search by product + weakness. Note NVD lags behind CVE publication, so absence here is weak evidence on its own.
4. **CVE List / cve.org search** — the authoritative record set; NVD is a downstream enrichment of it.
5. **Vendor/project channels** — release notes, CHANGELOG, security policy, closed PRs/commits that look like silent fixes, the issue tracker. A commit that quietly patches your bug means it may already be known (and possibly already has, or deserves, a CVE).
6. **Ecosystem-specific DBs** — e.g. WPScan for WordPress, Snyk DB, GitLab Advisory DB, Exploit-DB for public PoCs.
7. **Web/paper search** — blog posts, conference talks, a researcher's writeup. Someone may have described it without ever getting a CVE assigned (common — see below).

## The four outcomes

| What you find | What it means | Action |
|---------------|---------------|--------|
| **Nothing anywhere** | Likely novel | Proceed to disclose + request a CVE |
| **A public report/blog but no CVE** | Known issue, never formally tracked | You may still be able to get it a CVE — but you are *documenting a known issue*, not claiming discovery. Credit the original finder; request the ID as a reporter, honestly framed |
| **An existing CVE, same root cause/component** | Duplicate / "me-too" | Do **not** open a new CVE. If the existing record is wrong or incomplete, contribute to it (GHSA edit, or contact the assigning CNA). Your value is enrichment, not a new number |
| **An existing CVE, *different* component or a version range it doesn't cover** | Potentially distinct | Possibly a new CVE. Document precisely how it differs; the CNA will scrutinise this |

**On "known but no CVE":** this is genuinely common and legitimate. GitHub themselves advocate assigning CVEs even to low-severity, already-known issues. If you formalise a known-but-untracked bug, be scrupulous about attributing the original discovery in your writeup and in the `credits`; you are the reporter/coordinator, not necessarily the finder.

## Counting: one CVE or several?

CNAs apply counting rules (roughly: distinct root cause **and** distinct affected code path → distinct CVE). Pitfalls:

- **Same bug, many endpoints** → usually **one** CVE (one root cause).
- **Same class, different independent code paths** → possibly **several**.
- **A chain** (SSRF → metadata → cloud creds) → the *vulnerabilities* in the chain may each merit an ID; the *chain* itself is an attack scenario, not its own CVE.

Don't split one bug into five to pad a count. Moderators reverse-merge inflated submissions and it reads exactly as what it is.

## Output of this step

A dated novelty record (queries + results + links) and a clear statement: **novel / known-untracked / duplicate / distinct-variant**, with the reasoning. This goes in both the [report](../templates/vulnerability-report.md) and the [evidence package](08-evidence-package.md).

Next: [04 — CNA routing & scope](04-cna-routing-and-scope.md).
