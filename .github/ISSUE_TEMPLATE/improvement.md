---
name: Improvement
about: Enhance an existing feature — same surface, better behaviour or DX
title: "improvement: <short description>"
labels: ["improvement", "needs-triage"]
assignees: []
---

## Summary

<!-- One sentence: what existing feature is being improved, in what way.
Improvement = same user-visible feature gets better. If it's a new
capability, file a feature request instead. -->

## What needs to change

<!-- Be concrete. Reference the file / function / endpoint / screen that
changes. -->

- `path/to/file.java` — …
- `POST /api/...` — …

## Why

<!-- The cost of NOT making this change. Quantify if you can:
- "Refunds page takes 8s on tournaments with >50 registrations"
- "Players bounce off the registration screen 30% of the time when paid"
- "Support tickets mention this confusion 5+ times per week"

If there's no measurable pain, this might be a nice-to-have — call that out
explicitly so it can be triaged accordingly. -->

## Benefit

<!-- The expected outcome after the change ships:
- Performance: response time drops from X to Y.
- UX: support tickets on this topic drop.
- Maintainability: removes N lines of duplicated code; new format additions
  become a one-class change instead of an N-place change.
- Reliability: closes a race condition that fires under load.

Same as Why, but stated in the positive. -->

## Current behaviour

<!-- Describe how it works today, briefly. Link to the code path. -->

## Proposed behaviour

<!-- Describe how it should work after the change. Show diff in shape, not
a literal patch — that's for the PR. Include API/response changes if any
(and whether they're backwards-compatible). -->

## Backwards compatibility

- [ ] Backwards-compatible — no client changes needed
- [ ] Breaking change — coordinated client release required
- [ ] Migration window — see "Rollout plan" below

## Rollout plan

<!-- Optional. Phased rollout, feature flag, dark launch, percentage ramp.
Omit if the change is small enough to ship at once. -->

## Acceptance criteria

- [ ] Improvement is observable (metric / log / response time / screenshot).
- [ ] Existing tests still pass; new tests cover the improved path.
- [ ] No regression in adjacent flows (list them in the PR description).
- [ ] CHANGELOG / release notes updated if user-visible.

## Estimate

<!-- S / M / L -->

## Related

- Touches: #
- Depends on: #
- Original feature: #
