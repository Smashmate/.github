---
name: Refactor
about: Internal code restructure with no user-visible behaviour change
title: "refactor: <short description>"
labels: ["refactor", "needs-triage"]
assignees: []
---

## Summary

<!-- One sentence: which area of the code is being restructured. By
definition: no behaviour changes, no API changes, no schema changes.
If any of those are needed, file an improvement or feature instead. -->

## Why now

<!-- What's the cost of leaving the code as-is?
- Hard to extend (next format / next provider / next strategy is N-place change)
- Hard to test (cyclic CDI, deep mock chains, brittle setup)
- Hard to read (god class, mixed concerns, name doesn't match content)
- Duplicated logic across N call sites

Refactors with no concrete pain are usually wishlists — call that out and
expect lower priority. -->

## Scope

### In scope

- `path/to/file.java` — …
- `path/to/package/` — …

### Out of scope

<!-- What you're NOT touching. Important for refactor PRs: scope creep
turns a one-day refactor into a one-week argument. -->

## Approach

<!-- High-level strategy. Don't paste the whole plan — that goes in the PR.
Just enough that a reviewer can sanity-check the direction. -->

1. Extract …
2. Move …
3. Rename …
4. Delete …

## Behaviour-preservation evidence

<!-- How you'll demonstrate nothing changed: -->

- [ ] Existing test suite still 100% green (no scenarios deleted, none added).
- [ ] Snapshot of REST response shape pre/post the change.
- [ ] Manual smoke test of <main flow> in dev.

## Risks

<!-- What could go wrong, and how you'll catch it: -->

- Risk: …
- Mitigation: …

## Acceptance criteria

- [ ] All tests pass without modification (or only mechanical updates).
- [ ] No public API / endpoint / response-shape change.
- [ ] No schema change.
- [ ] Static analysis / lint clean.
- [ ] Reviewer can trace the before-after correspondence at a glance.

## Estimate

<!-- S / M / L -->

## Related

- Discussed in: #
- Enables: #  (e.g. follow-up feature that needs this restructure first)
