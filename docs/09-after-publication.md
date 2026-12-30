# 09 — After publication

The CVE is live and your credit is verified ([07](07-getting-and-verifying-credit.md)). Now convert it into professional capital — correctly, without over-claiming.

## Timing: publicise only after the fix / window

Do not post publicly until **either** the fix has shipped **or** your agreed disclosure window has lawfully expired. Posting a detailed writeup of an unpatched bug — even one with a CVE reserved — puts users at risk and burns your good-faith standing. When in doubt, lead with the *class* and *impact* and hold the deep technical detail until the patch is out.

## The LinkedIn / writeup sequence

A clean disclosure post, in this order:

1. **Headline:** the CVE ID + product + weakness, plainly. *"CVE-YYYY-NNNNN — <weakness> in <product>."*
2. **What it was:** 2–3 sentences, the class and the impact, no working payload.
3. **Responsible-disclosure line:** reported to the vendor on <date>, fixed in <version>, coordinated. This signals professionalism as much as the finding does.
4. **Credit to the maintainer** for a responsive fix (if they were). Goodwill compounds; today's grateful maintainer is tomorrow's reference.
5. **Link** to the authoritative advisory (the one that shows your credit) — not a bare NVD link that may lack it.
6. **Optional technical writeup** (blog/repo) once patched: the full source→sink story, what you looked for and why. This is the artifact that actually demonstrates skill.

Use the [LinkedIn post template](../templates/linkedin-post.md). Keep it factual; let the work speak. Avoid "I hacked X" framing — "I found and responsibly disclosed" is both more accurate and more credible.

## Putting CVEs on your CV

A CVE is a verifiable, third-party-attributed artifact — rare and valuable on a security CV. How to present it:

- **A dedicated "Published Vulnerabilities / CVEs" section** if you have ≥1. List each: `CVE-YYYY-NNNNN — <weakness> (<CWE>) in <product>`, with the advisory link and, if notable, the CVSS severity.
- **Lead with impact and rigor, not count.** Three VERIFIED, cleanly-disclosed CVEs beat twenty thin ones, and an interviewer *will* tell the difference. Don't pad.
- **Be precise about your role.** "Found and reported" vs "co-authored the advisory" vs "reported a known-but-untracked issue." Accuracy here is itself a signal.
- **Link the writeup** where you have one — it converts a number into demonstrated skill.

Use the [résumé-bullets template](../templates/resume-bullets.md).

## Interview prep: "walk me through a CVE you found"

This question separates people who got a number from people who can do the work. Prepare, per CVE, a 2–4 minute story:

1. **How you chose the target** — the authorized-code-review rationale. (Shows judgement and ethics.)
2. **The thesis and the hunt** — what class you suspected, source→sink, the control that was missing or bypassable.
3. **How you verified safely** — the sandbox, the canary, why your repro is deterministic. (Shows you don't just fuzz and hope.)
4. **Dedup** — how you confirmed novelty. (Shows rigor.)
5. **Disclosure** — vendor-first, the timeline, how you handled (un)responsiveness. (Shows professionalism.)
6. **Honest grading** — if it was STRONG SIGNAL not VERIFIED, say so and why. (This *builds* credibility; interviewers trust people who caveat.)

Have the [evidence package](08-evidence-package.md) open while you practice. Being able to show the dated trail, not just tell it, is the difference.

## What a CVE does and doesn't prove

Be honest with yourself and in interviews:

- **It proves:** you can find a real, novel vulnerability in real code, verify it, and run a professional disclosure. That's genuinely hard and genuinely valuable.
- **It doesn't prove:** seniority, breadth, or that every finding you'll ever make is high-severity. A low-severity CVE, cleanly done, is still a legitimate and respectable artifact — present it as exactly what it is.

## Don't stop at one

The pipeline is now muscle memory. The second CVE is faster than the first, the fifth faster still. Keep a running target list ([01](01-target-selection.md)), keep your identity consistent ([07](07-getting-and-verifying-credit.md)), and keep every package ([08](08-evidence-package.md)).

See also: [10 — PoC registries](10-poc-registries.md) for parallel credit paths, and [11 — Pitfalls & ethics](11-pitfalls-and-ethics.md) before you scale up.
