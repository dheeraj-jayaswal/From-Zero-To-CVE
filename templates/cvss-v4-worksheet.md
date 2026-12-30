<!--
CVSS v4.0 worksheet. Score the impact you DEMONSTRATED, not the one you hope for.
Use the official FIRST calculator (first.org/cvss/calculator/4-0) to produce the
final vector + score, then record your reasoning per metric here so you can defend it.
If the program/client requires v3.1, produce that instead and say which version.
-->

# CVSS v4.0 Worksheet — <finding>

Final vector: `CVSS:4.0/AV:_/AC:_/AT:_/PR:_/UI:_/VC:_/VI:_/VA:_/SC:_/SI:_/SA:_`
Score + rating: ___ (___)
Nomenclature used: CVSS-B / CVSS-BT / CVSS-BE / CVSS-BTE

## Base — Exploitability
| Metric | Value | Reasoning (one line each) |
|--------|-------|---------------------------|
| Attack Vector (AV) | N/A/L/P | <network-reachable? adjacent? local? physical?> |
| Attack Complexity (AC) | L/H | <any attacker-side conditions to overcome?> |
| Attack Requirements (AT) | N/P | <does exploitation need a specific precondition/race?> |
| Privileges Required (PR) | N/L/H | <auth level needed> |
| User Interaction (UI) | N/P/A | <none / passive / active> |

## Base — Impact (Vulnerable system)
| Metric | Value | Reasoning |
|--------|-------|-----------|
| Confidentiality (VC) | H/L/N | <what you demonstrated reading> |
| Integrity (VI) | H/L/N | <what you demonstrated modifying> |
| Availability (VA) | H/L/N | <demonstrated DoS?> |

## Base — Impact (Subsequent system)
| Metric | Value | Reasoning |
|--------|-------|-----------|
| Confidentiality (SC) | H/L/N | <downstream/other-component impact — only if demonstrated> |
| Integrity (SI) | H/L/N | |
| Availability (SA) | H/L/N | |

## Threat (optional, CVSS-BT)
| Metric | Value | Reasoning |
|--------|-------|-----------|
| Exploit Maturity (E) | X/A/P/U | <attacked/PoC/unreported — leave X if unknown> |

## Supplemental (informational only — no score effect)
| Metric | Value | Note |
|--------|-------|------|
| Automatable (AU) | X/N/Y | <wormable?> |
| Recovery (R) | X/A/U/I | |
| Safety (S) | X/N/P | <relevant for OT/ICS/IoT> |
| Provider Urgency (U) | X/Clear/Green/Amber/Red | |

## Scoring notes
- Base metrics represent intrinsic qualities (vendor/researcher-provided).
- CVSS-B alone is severity, not risk; CVSS-BTE approximates risk more closely.
- v4.0 scores are NOT directly comparable to v3.x — don't mix.
- Anything scored above what you demonstrated must be justified or dropped.

> FACT: Verified (2026-12-30) — CVSS v4.0 is the current FIRST standard; metric
> groups Base/Threat/Environmental/Supplemental; nomenclature CVSS-B/BT/BE/BTE.
> Source: first.org CVSS v4.0 spec. Always score with the official calculator.
