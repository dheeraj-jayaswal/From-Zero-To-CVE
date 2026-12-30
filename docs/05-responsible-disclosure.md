# 05 — Responsible disclosure

Vendor-first, coordinated, documented. This is both the ethical path and, increasingly, the legally-protective one. It is also a hard prerequisite for most CNAs: a dated, good-faith contact is part of the submission.

## The prerequisite, stated plainly

**Every "vendor contacted" must be true.** A real, dated, private-first contact to the right channel. You do not need a reply to proceed to a coordinator or CNA-LR later, but the contact itself must be genuine. Never tick "vendor was notified" on a submission form when you didn't, or when you only posted a public issue. CNAs and coordinators treat a false attestation as grounds to reject and to distrust your future work.

## Find the right channel (in priority order)

1. **`SECURITY.md` / security policy** in the repo or site (`/.well-known/security.txt` for web).
2. **GitHub Private Vulnerability Reporting**, if the repo has it enabled (Security tab → Report a vulnerability). Private by construction; ideal.
3. **PSIRT / security email** (`security@`, published advisory contact).
4. **Maintainer direct contact** as a last resort if no security channel exists — private email/DM, not a public issue.

Never open with a public GitHub issue, a public forum post, or a tweet. If none of the above exists, document that you looked (screenshots, dated) and proceed to a private maintainer contact.

## What goes in the first contact

Enough to let them reproduce and fix; nothing that arms a bystander. Use the [disclosure-email template](../templates/disclosure-email.md). Include:

- Affected product + exact version(s)
- Vulnerability class (CWE) and a clear technical description
- Reproduction steps / minimal PoC (private channel only)
- Impact
- Your proposed disclosure timeline
- Whether you intend to request a CVE and your preferred route
- How you want to be credited (name/handle + role) and a request that they credit you if they assign

Keep it professional and non-adversarial. You want a fix and a credit, not a fight.

## Disclosure timelines

Common, defensible windows (state yours in the first email; be willing to extend for good-faith progress):

| Model | Window | Notes |
|-------|--------|-------|
| **Industry-standard coordinated** | **90 days** to public disclosure | The widely-accepted default (Project Zero-style). Extendable on request for a fix in progress |
| **CERT/CC** | **45 days** typical | Coordinator-driven |
| **Shorter, by agreement** | 30 days | For simple fixes / responsive vendors |
| **Actively exploited in the wild** | Accelerated | Defender interest may justify faster disclosure; coordinate with a CERT |

The principle: give a reasonable chance to fix, keep communicating, and don't let a vendor's silence become an *indefinite* embargo on a real risk to users. Document every message with dates.

## The hard rule on PoCs

**Never paste a working exploit string into a public channel while the bug is unpatched.**

- Private report: full PoC is appropriate — it's how they reproduce and fix.
- Public advisory *after* the fix ships (or after the window lawfully expires with no fix): technical detail is fine and valuable; still prefer demonstrating the flaw over shipping a turn-key weapon.
- Public issue tracker on an unpatched bug: description of the *class* and *impact* only, no working payload, and ideally not even that until coordinated.

This protects users during the window and keeps you on the right side of the "good-faith researcher" line that disclosure policies and safe-harbor clauses depend on.

## When to bring in a coordinator (CERT/CC et al.)

- The vendor is unresponsive or hostile.
- The bug affects **many** downstream products (a library used everywhere).
- Multiple vendors need to coordinate a simultaneous fix.
- You want a neutral third party to manage timeline and assignment.

A coordinator can hold the embargo, chase the vendor, and handle CVE assignment — useful when you're one researcher against an unresponsive org.

## Document everything, dated

Every email, every response, every deadline. This record:

- satisfies the CNA's "vendor contacted" requirement,
- establishes your timeline if the vendor later disputes it,
- becomes part of your [evidence package](08-evidence-package.md),
- and is your proof of good faith if anyone ever questions your conduct.

Next: [06 — Submission walkthroughs](06-submission-walkthroughs.md).
