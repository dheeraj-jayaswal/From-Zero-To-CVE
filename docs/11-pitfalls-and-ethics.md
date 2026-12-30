# 11 — Pitfalls & ethics

The failure modes that turn a CVE hunt into a reputational or legal problem. Read this before you scale up volume — the mistakes compound.

## CVE farming (don't)

**CVE farming** = chasing a high *count* of CVEs over genuine impact: splitting one bug into many, filing trivial or non-security "bugs," targeting dead/abandoned projects nobody runs, or mass-filing low-quality reports to inflate a number on a CV.

Why it backfires:
- **Moderators merge and reject** inflated/split submissions; your count shrinks *and* your submitter reputation drops.
- **Experienced interviewers read the list, not the number.** A wall of thin CVEs against abandoned PHP projects reads as farming and is a negative signal.
- **You can get rate-limited or scrutinised** by a coordinator CNA, slowing your legitimate future work.

Three VERIFIED, cleanly-disclosed, real-impact CVEs beat thirty thin ones. Always.

## The dispute risk (and the VulDB example)

CVEs can be **disputed** — by the vendor (who may argue it's not a vuln, or is config-dependent) or by the community. Disputes happen on the record and are public. To minimise:

- Only file genuine security boundary crossings in **default/reasonable** configurations. Note any required config honestly.
- Grade honestly; don't file THEORETICAL as VERIFIED.
- Keep the vendor correspondence — it's your defence if they later dispute.

> Context: high-volume coordinator CNAs have faced public disputes over contested or low-quality assignments. In October 2025, an oss-security thread challenged a batch of VulDB-assigned CVEs (e.g. against GNU Bison, dnsmasq) as not being real vulnerabilities, with a CVE Board member suggesting some be disputed. FACT: Verified (2026-12-30) that the thread exists and made these claims (openwall oss-security, 2025-11-01); the *merits* of each disputed CVE are contested and I take no position. The lesson is directional: a CNA accepting your submission does not make a non-vuln a vuln, and a weak submission can end up publicly disputed with your name on it.

## False "vendor contacted" attestations (never)

Ticking "vendor was notified" when you didn't, or counting a public issue as "contact," is a false attestation. It's grounds for rejection, it undermines the coordinated-disclosure norm everyone relies on, and it marks you as untrustworthy to the CNA. The contact must be **real, private-first, and dated**. No exceptions, no shortcuts. (See [05](05-responsible-disclosure.md).)

## Unclaimable IDs (RESERVED / RBP)

You cannot "claim" a RESERVED or Reserved-But-Public CVE ID you saw referenced somewhere. Only the owning CNA populates it. Finding a public reference to an empty ID is something to *report* (MITRE's RBP form), not an ID to attach your finding to. Trying to adopt one is a misunderstanding of the model ([00](00-fundamentals.md)).

## Authorization — the line that ends careers if crossed

- **Open-source code review and testing your own build:** fine, no engagement needed.
- **Live systems you don't own:** need scoped authorization (SOW, bug-bounty scope, VDP). A readable public repo is not permission to attack a hosted instance.
- **Bug-bounty scope is literal.** In-scope asset list = the line. "Basically the same backend" is not in scope unless it's listed.
- **Do not exfiltrate real data to "prove" impact.** Demonstrate the boundary crossing with a canary; stop at proof of access, don't pull records. Pulling real data can convert a valid finding into a crime regardless of good intent.

If you can't name your authorization, you don't have it. Walk away.

## Impact honesty

Don't inflate CVSS or impact to make a finding look bigger. Score the impact you **demonstrated**; note plausible escalation separately and labelled. An inflated CVSS invites a vendor dispute and a downgrade that's now public next to your name.

## Standards currency (a correctness pitfall)

Every CVE/CVSS/CWE/CNA fact in a submission or deliverable must be **verified this session**, not remembered:

- CVSS: score in the version the program/client requires; **v4.0** is current but many programs still want v3.1 — produce the one asked for and say which.
- CWE: current list is **v5.0 / Schema 8.0** (2026-12-30); category numbers and the Top 25 shift yearly.
- CNA rules / forms: **v4.2.x**; MITRE forms refreshed May 2026. Re-check before relying.

A value being written in a prompt, a template, or an old report of yours is **not** evidence it's still correct. Re-verify or label Unverified.

## The quiet one: don't become the harm you disclose

- Don't publish working exploits for unpatched bugs to "pressure" a vendor.
- Don't dox or pressure maintainers; many are unpaid volunteers.
- Don't use a CVE as leverage ("fix it or I drop it early") outside a legitimate, pre-stated disclosure timeline.
- Don't attach your finding to someone else's discovery without crediting them.

The entire value of a CVE on your CV rests on the *credibility* of the process behind it. Protect that credibility; it's the actual asset.

---

Back to the [README](../README.md) · the [templates](../templates/) operationalise all of this.
