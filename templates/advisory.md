<!--
Public advisory template (for a GHSA body, a repo SECURITY advisory, or your own
writeup). Publish ONLY after the fix ships or the window lawfully closes.
On unpatched bugs: class + impact only, no working payload.
-->

# <Product> <version> — <Weakness> (<CWE-id>)

**CVE:** CVE-YYYY-NNNNN  (or "CVE requested / pending")
**Severity:** CVSS v4.0 <vector> (<score>, <rating>)
**Affected:** <version range>
**Fixed in:** <version>
**Credit:** <your identity>, role: <finder/reporter>

## Overview
<2–3 sentences: the weakness, the component, the impact. Authoritative and objective.>

## Description
<Technical detail appropriate to the disclosure state. Post-fix: the source→sink
story is fine and valuable. Describe the flaw; prefer demonstrating over shipping a
turn-key weapon.>

## Impact
<What's at risk: confidentiality / integrity / availability, who, under what access.>

## Affected versions & remediation
- Affected: <range>
- Fixed: <version> — upgrade to this or later.
- Workaround (if any): <mitigation for those who can't upgrade yet>

## Timeline
| Date | Event |
|------|-------|
| YYYY-MM-DD | Reported privately to vendor |
| YYYY-MM-DD | Vendor acknowledged |
| YYYY-MM-DD | Fix released |
| YYYY-MM-DD | CVE assigned |
| YYYY-MM-DD | Public disclosure |

## References
- <advisory URL>
- <fix commit / release notes>
- <CWE link>

## Acknowledgements
<Thank the maintainer for a responsive fix, if applicable.>
