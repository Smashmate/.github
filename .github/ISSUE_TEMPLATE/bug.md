---
name: Bug report
about: Something is broken — observed behaviour differs from documented / expected
title: "bug: <short description of the symptom>"
labels: ["bug", "needs-triage"]
assignees: []
---

## Summary

<!-- One sentence: what's broken and where. Lead with the symptom, not the
suspected cause. -->

## Severity

- [ ] **S0** — production down / data loss / security exposure (page oncall)
- [ ] **S1** — major flow broken for many users, no workaround
- [ ] **S2** — flow broken but has a workaround, or affects a minority
- [ ] **S3** — cosmetic / minor / edge case
- [ ] **S4** — quality-of-life nitpick

## Environment

| | |
| --- | --- |
| Surface | Web admin / mobile (iOS / Android) / API direct |
| App version | e.g. v1.4.2 or commit SHA |
| Server | prod / staging / dev |
| Server commit | e.g. `b348e6a` |
| Browser / OS | e.g. Safari 17.4 / iOS 17 / Chrome 124 / Linux |
| User role | PLAYER / CLUB_OWNER / ADMIN |
| Tenant / facility | name + UUID if relevant |

## Steps to reproduce

<!-- Numbered, deterministic. A teammate should be able to follow these on a
fresh dev environment and see the same problem. If reproduction requires
specific data state, describe it in step 0. -->

0. Seed: …
1. …
2. …
3. …

## Expected behaviour

<!-- What the documented / spec / common-sense outcome should be. Quote the
spec section if relevant: TOURNAMENT.md §<section>. -->

## Actual behaviour

<!-- What happens instead. Include exact error messages, HTTP status, response
JSON, UI state. Don't paraphrase — copy-paste. -->

## Logs / screenshots / network capture

<!-- Server logs (`mvn quarkus:dev` stdout, Quarkus log file), browser
DevTools network tab, screenshots of the UI. Mark any PII you redacted. -->

```
<paste logs / response body here>
```

## Frequency

- [ ] Always (100%)
- [ ] Often (≥50%)
- [ ] Intermittent (<50% — please describe what changes between attempts)
- [ ] Once — could not reproduce after

## Suspected cause / first guess

<!-- Optional. If you have a hypothesis (a specific commit, a recent
deployment, a race condition), share it. Don't worry about being wrong. -->

## Workaround

<!-- Anything users can do today to avoid the bug. "None known" is a valid
answer. -->

## Regression?

- [ ] This used to work — last known good version: …
- [ ] Never worked
- [ ] Don't know

## Acceptance criteria

- [ ] Repro steps no longer reproduce the bug.
- [ ] Regression test added (unit / integration / cucumber, as appropriate).
- [ ] Logs / observability surface confirm the fix in staging.
- [ ] CHANGELOG / release notes updated if user-visible.

## Related

- Possibly related: #
- Same root cause as: #
