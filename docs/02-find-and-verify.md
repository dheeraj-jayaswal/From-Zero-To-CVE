# 02 — Find & verify

The loop that turns a lead into a defensible finding. The output of this doc is: a reproduction you can run on demand, an honest EVIDENCE grade, and the facts you'll need for the report.

## The loop

```
  thesis ──► locate source ──► trace to sink ──► reproduce in sandbox ──► grade ──► (dedup)
    ▲                                                                        │
    └──────────────── refine or discard if it doesn't hold ◄────────────────┘
```

### 1. Thesis
State the bug as a sentence before you prove it: *"Unauthenticated input to parameter `X` reaches `Y` without sanitisation, allowing Z."* A thesis you can't phrase this way is not ready.

### 2. Locate the source (untrusted input)
Map entry points: HTTP params, headers, cookies, file uploads, env vars, config files, deserialized blobs, CLI args, IPC, message queues. For a package, the "source" is the public API surface that a consuming app feeds untrusted data into.

### 3. Trace source → sink
Follow the data to a dangerous sink without an adequate control in between:

| Sink | Weakness (CWE) |
|------|----------------|
| SQL query string | CWE-89 SQL injection |
| HTML/DOM render | CWE-79 XSS |
| `system()` / `exec` / shell | CWE-78 OS command injection |
| file path open/read/write | CWE-22 path traversal |
| deserializer (`pickle`, `unserialize`, Java readObject) | CWE-502 deserialization |
| outbound request from server-controlled URL | CWE-918 SSRF |
| auth/authorization decision | CWE-287 / CWE-862 / CWE-639 |
| template engine | CWE-1336 SSTI |

Read the control that *should* stop it. "There is no control" and "the control is bypassable because ___" are both findings; "I didn't find the control" is not — keep reading.

> CWE IDs above are standard mappings. FACT: label each one in your actual report against the current CWE list (v5.0, 2026-12-30) — don't assert a CWE number from memory in a deliverable.

### 4. Reproduce safely in a sandbox
Non-negotiable. Stand up the vulnerable version yourself and prove it, host-safe:

- **Isolate.** Container or VM, no network egress to anything you don't own. For SSRF, point the "internal" target at a fake metadata endpoint you control, never a real one.
- **Pin the version.** Record exact version/commit. "Latest" is not a version.
- **Minimise the PoC.** Smallest input that demonstrates the boundary crossing. You are proving *existence and impact*, not building a weapon.
- **Use a canary, not real data.** Sentinel string (e.g. a unique token) so your proof is unambiguous and contains nothing sensitive.
- **Capture deterministically.** Exact request/response, exit codes, the sentinel appearing where it shouldn't. Script it so it re-runs identically.

If you cannot reproduce it, you do not have a VERIFIED finding — and that is fine, grade it honestly below.

### 5. Grade the evidence
This is the EVIDENCE scale. It governs how you describe the finding *everywhere* downstream.

| Grade | Bar | How you may describe it |
|-------|-----|-------------------------|
| **VERIFIED** | Reproduced safely, impact demonstrated, deterministic | "confirmed", submit with confidence |
| **STRONG SIGNAL** | Strong code/behaviour indicator; one step short of full repro (e.g. missing a working trigger, or impact inferred) | "strong indicator, pending validation" — never "confirmed" |
| **WEAK SIGNAL** | Anomaly / suspicious pattern, insufficient proof | keep investigating; do not submit |
| **THEORETICAL** | Plausible from reading, no realistic exploit shown | do not submit as a vuln |

**Do not upgrade a grade without the evidence to justify it.** A coordinator CNA's moderator will try to reproduce; if your "VERIFIED" doesn't reproduce, you lose credibility for every future submission. Submit VERIFIED, occasionally STRONG SIGNAL *with the gap stated plainly*; never below.

## What to record while it's fresh (feeds the report)

- Product, exact affected version(s), and the fixed version if known
- Component / file / function / parameter
- The thesis, confirmed
- CWE class (to verify against current list)
- Preconditions (auth level, config, privileges)
- Impact, concretely (what an attacker gains)
- The minimal reproduction (as a script + captured output)
- Your EVIDENCE grade and, if not VERIFIED, exactly what's missing

Pour this straight into the [vulnerability-report template](../templates/vulnerability-report.md).

## Two failure modes to watch

- **Confirmation bias.** You want it to be a bug. Spend equal effort trying to *disprove* it — find the sanitiser, the prepared statement, the allowlist you missed. The ones that survive that are the ones worth filing.
- **Impact inflation.** "Could theoretically lead to RCE" when you showed a reflected value. Describe the impact you *demonstrated*, note the plausible escalation separately and label it. CVSS follows demonstrated impact, not hoped-for impact.

Next: [03 — Dedup & novelty](03-dedup-and-novelty.md).
