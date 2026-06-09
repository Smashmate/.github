---
name: Security issue (already disclosed)
about: Track a security finding that has already been disclosed privately, or a hardening task
title: "security: <short description>"
labels: ["security", "needs-triage"]
assignees: []
---

> **STOP** — if this vulnerability is **not yet disclosed**, do NOT file a
> public issue. Email `security@smashmate.tr` first. Use this template only
> for findings that have already been reported through the disclosure
> channel and are being tracked openly, or for proactive hardening tasks
> that don't expose an active exploit path.

## Summary

<!-- One sentence: what the weakness is, where it lives. Avoid step-by-step
exploitation details in a public issue — link to the private disclosure
ticket instead. -->

## Category

- [ ] Auth / authorization (RBAC bypass, token forgery, session fixation)
- [ ] Input validation (injection, SSRF, deserialisation)
- [ ] Data exposure (PII leak, IDOR, log scrubbing)
- [ ] Crypto (weak hash, weak randomness, key handling)
- [ ] Dependency (CVE in a library)
- [ ] Configuration (insecure default, missing security header)
- [ ] DoS / rate limiting
- [ ] Other — describe:

## Severity (CVSS or qualitative)

- [ ] Critical
- [ ] High
- [ ] Medium
- [ ] Low
- [ ] Informational

CVSS vector (if calculated): `CVSS:3.1/...`

## Affected surface

| | |
| --- | --- |
| Component | e.g. `TournamentRegistrationService`, `RefundAdminResource` |
| Affected versions | first vulnerable / last vulnerable (commit / tag) |
| User-reachable? | yes / no — does it need a logged-in user? what role? |
| Authentication required? | yes / no |

## Impact

<!-- What an attacker could achieve. Focus on the worst-case credible
scenario, not theoretical extremes. -->

## Disclosure status

- [ ] Privately disclosed via security@smashmate.tr on YYYY-MM-DD
- [ ] Discovered internally — no external reporter
- [ ] CVE filed: CVE-YYYY-NNNNN
- [ ] Coordinated disclosure date: YYYY-MM-DD

## Proposed fix

<!-- High level. No exploit code in this issue. Patch details belong in the
PR review thread that lands the fix. -->

## Acceptance criteria

- [ ] Vulnerability no longer reproducible from the documented path.
- [ ] Regression test in `<test-file>` that would have caught this.
- [ ] Audit log / observability entry confirms the fix in staging.
- [ ] Disclosure timeline closed (notify reporter, update changelog, file
      CVE if applicable).
- [ ] Adjacent code paths reviewed for the same class of issue.

## Related

- Disclosure ticket (private): …
- Similar past issue: #
- Library CVE: …
