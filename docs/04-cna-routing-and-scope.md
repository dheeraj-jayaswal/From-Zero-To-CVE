# 04 — CNA routing & scope

Who assigns your CVE depends entirely on the product. Route wrong and you either get ignored or you step on another CNA's scope and get bounced. This is the decision that most first-timers get wrong.

## The decision table

Work top to bottom; take the first row that matches.

| If the affected product… | Route to | How |
|--------------------------|----------|-----|
| …is made by a vendor that is **itself a CNA** (Microsoft, Apache, Google, GitLab, etc.) | **That vendor's CNA** | Use the vendor's security contact / PSIRT / advisory process. Check the CNA list for their contact + scope |
| …is **open source hosted on GitHub**, maintainer reachable | **GitHub (via GHSA)** | Ask the maintainer to open a repository security advisory and request the CVE; GitHub is a CNA for OSS. See [06](06-submission-walkthroughs.md) |
| …falls under a **coordinator CNA's scope** (sector/geography/ecosystem) or you want help coordinating | **That coordinator** (e.g. a national CERT, CERT/CC, VulDB) | Submit through the coordinator's process |
| …is **ICS / OT / medical device** | **CISA ICS CNA-LR** | Report via CISA ICS |
| …has **no CNA, no reachable maintainer, no coordinator** that fits | **MITRE CNA-LR** (genuine last resort) | CVE Request web form. See [06](06-submission-walkthroughs.md) |

> FACT: Verified (2026-12-30) — The authoritative, current list of CNAs and their scopes/contacts is at cve.org → Partner Information / List of Partners. Always check it live; CNAs are added and scopes change.

### How to check a vendor's CNA status and scope

1. Go to the CNA list on cve.org.
2. Search the vendor. If present, note their **scope** statement and **contact method** — you must submit through *that*, and only for products inside their stated scope.
3. If the vendor is a CNA but the specific product is *outside* their declared scope, it may fall to a coordinator or MITRE CNA-LR. Read the scope carefully; this is a common trap.

## Vendor-CNA priority (and the escalation path)

If the vendor is a CNA, they get first refusal — that is the rule, and it's also the fastest clean path when they're responsive. But:

- You must contact them first and give them a reasonable chance.
- If they **decline to assign** despite a valid vulnerability, or **don't respond** within a reasonable window, you have an escalation path: the MITRE CNA-LR "Request a CVE ID" form explicitly supports escalation when a vendor CNA has been contacted and you have reason (their response, or elapsed time) to escalate. Include their reply (or evidence of your attempts and the timeline).

> FACT: Verified (2026-12-30) — MITRE's "Request a CVE ID" web form may be used where the vendor is a participating CNA, you have already requested from them, and you believe you have valid reason to escalate. Source: cve.mitre.org data_sources / MITRE CNA-LR pages.

## What the MITRE CNA-LR will and won't do

- **Will:** assign/publish a CVE when no designated CNA covers the product, or on a valid dispute, *if* it judges the claim unique and valid; accept a request from the discoverer if the supplier is unwilling to submit or can't be contacted.
- **Won't:** act as your coordinator in the CVD process. A CNA-LR request does not make MITRE a coordinator — you still run the vendor contact yourself.

> FACT: Verified (2026-12-30) — Source: mitre.github.io/mitre-cve-roles/CNA-LR/. Note: the MITRE CNA-LR web forms were refreshed in May 2026; a legacy form remains available in parallel.

## Scope self-check before you submit anywhere

Before routing, confirm your finding actually qualifies for the authority you're about to use:

- [ ] It's a **vulnerability** (crosses a security boundary), not a hardening suggestion or a bug with no security impact.
- [ ] The **product and version(s)** are identified.
- [ ] It is **not already covered** (you did [03](03-dedup-and-novelty.md)).
- [ ] You have, or are initiating, **good-faith vendor contact** (you're about to do [05](05-responsible-disclosure.md)).
- [ ] The target of the route **matches the product's scope** (vendor CNA only for in-scope products; coordinator only within its sector/ecosystem; CNA-LR only as last resort).

## A worked routing example (generic)

> You find a path traversal (CWE-22) in an open-source Python file-sync library, maintained on GitHub, maintainer active. The vendor is not itself a CNA. → **Route: GitHub GHSA.** Contact the maintainer privately (GitHub private vulnerability reporting if enabled, else the security policy contact), ask them to open a repository advisory and request the CVE through GitHub. You get credited in the advisory's `credits`. If the maintainer is unresponsive after a reasonable window and the library is not otherwise covered, escalate to **MITRE CNA-LR** with your documented contact attempts.

Next: [05 — Responsible disclosure](05-responsible-disclosure.md).
