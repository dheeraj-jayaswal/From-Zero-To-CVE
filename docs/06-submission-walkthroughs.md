# 06 — Submission walkthroughs

Three concrete routes, step by step. Pick the one [04](04-cna-routing-and-scope.md) pointed you to. All three assume you've done [02](02-find-and-verify.md), [03](03-dedup-and-novelty.md), and initiated [05](05-responsible-disclosure.md).

> I never submit on anyone else's behalf or enter anyone's credentials. You submit from your own account so the credit ties to you. The steps below are what *you* do; the copy you paste comes from the [templates](../templates/).

---

## Route A — GitHub Security Advisory (GHSA)

For open-source projects hosted on GitHub. GitHub is a CNA and can assign the CVE as part of the advisory.

**Key constraint:** as a researcher you generally **cannot** open a GHSA on a repo you don't administer. The maintainer opens the advisory (or accepts your private report), and only the advisory creator can credit you. So the flow is: report privately → maintainer opens advisory → they request the CVE → they credit you.

> FACT: Verified (2026-12-30) — "If you are a security researcher, you should directly contact maintainers to ask them to create security advisories or issue CVEs on your behalf in repositories that you don't administer." / "Only the creator of the advisory can credit you." Source: docs.github.com — creating/creating a repository security advisory.

### Steps

1. **Report privately.** If the repo has **Private Vulnerability Reporting** enabled: repo → **Security** tab → **Report a vulnerability** → fill the form (this *is* a draft advisory you co-author privately). If not enabled, use the security policy contact and ask them to open one.
2. **Co-author the advisory.** In the draft, provide: affected product, **affected version ranges** (required before publish/CVE request), CWE, description, severity (CVSS v4.0 vector), references. Use the [advisory template](../templates/advisory.md).
3. **CVE identifier dropdown.** The creator selects whether they already have a CVE ID or will **request one from GitHub**. For a new finding: "Request CVE ID later" → a **Request CVE** button appears.
4. **Credit.** The creator adds you in the **Credits** section with a credit type (the types mirror the CVE v5 schema — `reporter`, `finder`, etc.). You receive an invitation and must **accept** it; once accepted and published, your username is public on the advisory and on your GitHub profile.
5. **Request the CVE.** The creator clicks **Request CVE**. GitHub reviews (typically within ~72 hours). If eligible, GitHub reserves a CVE ID. Requesting a CVE does **not** make the advisory public.
6. **Publish + propagate.** When the maintainer publishes the advisory and the fix is out, GitHub publishes the CVE to the MITRE/CVE database and the GitHub Advisory Database. Deletes the temporary private fork.

> FACT: Verified (2026-12-30) — ~72-hour review; "Requesting a CVE identification number doesn't make your security advisory public"; credit accept/decline flow; publication propagates to CVE List + Advisory DB. Source: docs.github.com — about/publishing a repository security advisory; github.blog — giving credit for security advisories.

### If the maintainer won't engage
Document your dated attempts and escalate to **MITRE CNA-LR** (Route C) with the contact record. Do not open a public issue with the PoC to force their hand.

---

## Route B — VulDB (coordinator CNA)

A broad-scope coordinator CNA + NVD ADP. Good when the vendor has no CNA, the project isn't on GitHub, or you want a coordinator to handle assignment. You submit; their moderation team does the technical analysis and assigns.

> FACT: Verified (2026-12-30) — "VulDB is an officially certified CVE Numbering Authority (CNA) by MITRE and Authorized Data Publisher (ADP) by NIST NVD… You are able to submit a new vulnerability to our database and request a CVE assignment." Source: vuldb.com/kb/cna; vuldb.com/kb/submission (submission policy updated 2026-03-22).

### Prerequisites VulDB states
- **No CVE already assigned**, and **no assignment in process by another CNA**.
- If you **contacted another CNA/vendor** first and got a reply, **include that reply** so they can coordinate properly. (This is also your truthful vendor-contact record from [05](05-responsible-disclosure.md).)
- Submission communication is **confidential and embargoed** until disclosure.

### Steps

1. **Create/sign in to your own VulDB account.** Credit attaches to the submitting account — it must be yours.
2. **Submit a new vulnerability** via their submission form. Supply, per the [report template](../templates/vulnerability-report.md):
   - Product + exact affected version(s)
   - Vulnerability type + CWE
   - Affected component / endpoint / parameter
   - PoC / reproduction (confidential channel)
   - Impact
   - Your EVIDENCE grade (state it honestly; if STRONG SIGNAL, say what's unproven)
   - Novelty/dedup result from [03](03-dedup-and-novelty.md)
   - CVSS v4.0 vector with your reasoning
   - Any prior vendor/CNA correspondence
3. **The CVE request.** The submission form governs whether a CVE ID is *requested* for the entry. Understand the distinction:
   - **Committer credit** (and reputation/points in your VulDB profile) come from the accepted submission itself.
   - The **CVE checkbox/request** governs only whether a **CVE ID** is assigned to the entry. You can be credited on a VulDB entry that does/doesn't carry a CVE. For a CVE, ensure the CVE assignment is requested.
4. **Moderation.** Their team performs technical analysis to prepare the entry and the CVE assignment. Respond quickly to any clarification — this is where your clean evidence package pays off.
5. **Vendor notification.** Per CNA Operational Rules, the CNA notifies the vendor. VulDB informs the vendor before disclosure where possible.
6. **Assignment + disclosure.** On acceptance, the CVE is assigned and the entry disclosed per the embargo. You'll see it in your VulDB profile ("cockpit").

> Note: VulDB does not pay bounties for submissions affecting non-VulDB products. You're here for the CVE and the credit, not a payout.

### Reputation caveat
VulDB (like any high-volume coordinator) has faced public disputes over low-quality or contested assignments. Submit only VERIFIED (or clearly-caveated STRONG SIGNAL) findings with real vendor contact. Your submitter quality is tracked and affects how fast future submissions move. (More in [11](11-pitfalls-and-ethics.md).)

---

## Route C — MITRE CNA of Last Resort

Genuine last resort: no vendor CNA, no reachable maintainer, no fitting coordinator — or a valid escalation from an unresponsive vendor CNA.

> FACT: Verified (2026-12-30) — Use for "all vulnerabilities… not already covered by a CNA." The CNA-LR web form was refreshed in May 2026 (new site mitre.github.io/mitre-cve-roles); the legacy form remains available in parallel. Source: mitre.github.io/mitre-cve-roles; cve.org contact pages.

### Steps

1. **Go to the current CVE Request web form** (via mitre.github.io/mitre-cve-roles → CVE ID Requests; legacy form still works).
2. **Add `cve-request@mitre.org` and `cve@mitre.org` as safe senders** before you submit — their replies are easy to miss in spam.
3. **Select request type "Request a CVE ID."**
4. **Provide the required record info** (the CVE assignment information format): `[VULNTYPE]`, `[VENDOR]`/`[PRODUCT]`, `[VERSION]`, `[PROBLEMTYPE]` (CWE), `[REFERENCES]` (must be URLs), `[DESCRIPTION]` (plain-language, with enough detail to show uniqueness), `[ASSIGNINGCNA]`. Pull from the [report template](../templates/vulnerability-report.md).
5. **If escalating from a vendor CNA**, state that you already requested from them and why you're escalating (their response or elapsed time); attach the correspondence.
6. **Submit** (with the security code). You get a request/tracking identifier. The pre-publication tracking number is of the form `CAN-YYYY-NNNNNNN` until a CVE ID is issued.
7. **When you publish**, come back and submit **"Notify CVE about a Publication"** with the public reference so the record is published to the CVE List.

### What MITRE CNA-LR needs to see
Uniqueness and validity. The `[DESCRIPTION]` must demonstrate the vuln is distinct — this is exactly where your [03 dedup](03-dedup-and-novelty.md) work and a crisp description earn the assignment. MITRE won't coordinate disclosure for you; you run the vendor contact.

---

## After any route

Whichever route assigned the ID, go to [07 — Getting & verifying credit](07-getting-and-verifying-credit.md). Don't assume the credit propagated — verify it.
