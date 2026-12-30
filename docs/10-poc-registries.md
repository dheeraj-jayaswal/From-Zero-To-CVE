# 10 — PoC registries (parallel credit)

A CVE credits you for *finding* a vulnerability. There is a separate, parallel track that credits you for the *exploit/detection artifact*. These are complementary: a bug can have a CVE **and** an Exploit-DB entry **and** a Metasploit module **and** a Nuclei template, each crediting (potentially different) people.

Only publish any of these **after** the fix has shipped or the disclosure window has lawfully closed. A public exploit for an unpatched bug is not a credit move, it's a harm.

## The three real registries

| Registry | What it credits | How you're credited | Submission |
|----------|-----------------|---------------------|------------|
| **Exploit-DB** (OffSec) | A working PoC/exploit for a (usually public) vuln | `Author` field on the EDB entry; EDB-ID assigned | Email one exploit per message to the address on exploit-db.com/submit, exploit as an attachment, title as subject; they verify/test/catalog |
| **Metasploit Framework** (Rapid7) | A production exploit/auxiliary module | Module author metadata + git history credit | Pull request to `rapid7/metasploit-framework` following their module dev + contribution guidelines |
| **Nuclei Templates** (ProjectDiscovery) | A *detection* template for the vuln | `info.author` field (your GitHub handle) + git history | Pull request to `projectdiscovery/nuclei-templates`; template carries `classification: { cve-id, cwe-id }` |

> FACT: Verified (2026-12-30) — Exploit-DB submission process (one exploit per email, attachment, OffSec-run), author credit + EDB-ID: exploit-db.com/submit. Nuclei template `info.author` and `classification.cve-id`/`cwe-id` fields: projectdiscovery nuclei-templates docs. Metasploit modules carry author metadata and are contributed via PR to rapid7/metasploit-framework (contribution/module-dev guidelines).

### Which to pursue
- **Nuclei template** is the most portfolio-friendly and lowest-risk: it's a *detector*, not a weapon, it's a clean GitHub PR with public credit, and it demonstrates you can operationalise a finding for defenders. Strong CV signal, minimal harm surface.
- **Metasploit module** is high-signal but high-effort and only appropriate for issues where a module is genuinely useful and the bug is patched/public. Follow their quality bar.
- **Exploit-DB** suits standalone PoCs; make sure it's non-weaponized-beyond-demonstration and that publishing is appropriate for the disclosure state.

## KEV is NOT a credit path

**CISA's Known Exploited Vulnerabilities (KEV) catalog does not credit researchers.** It's a defender-prioritisation list of CVEs observed exploited in the wild. Appearing in KEV says something about a vulnerability's real-world exploitation; it attributes nothing to the person who found or exploited it. Do not list "got a CVE into KEV" as a personal credit — it isn't one, and security people will notice the misunderstanding.

> FACT: Verified (prior research, consistent with CISA KEV documentation) — KEV entries reference CVE IDs and vendor/product/remediation data; there is no researcher-credit field. Treat as Likely-current; re-check CISA's KEV schema if you intend to state this in a deliverable.

## How these interact with your CVE record

- The CVE `credits` field and these registries are **independent**. Being the EDB author doesn't put you in the CVE credits, and vice versa.
- For a complete, honest portfolio entry, link **all** artifacts for a given bug: the CVE/advisory (finding credit), and any EDB/Metasploit/Nuclei artifact (exploit/detection credit), making clear which role you held for each.
- If *someone else* wrote the module/template for your CVE, that's normal and fine — credit them; your contribution is the finding.

Next: [11 — Pitfalls & ethics](11-pitfalls-and-ethics.md).
