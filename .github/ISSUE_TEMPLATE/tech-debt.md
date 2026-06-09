---
name: Tech debt
about: Known shortcut, workaround, TODO, or fragile area that needs paying down
title: "debt: <short description>"
labels: ["tech-debt", "needs-triage"]
assignees: []
---

## Summary

<!-- One sentence: what corner was cut and where it lives. Be honest about
why — debt isn't a moral failing, it's a deliberate trade-off that needs
to be repaid eventually. -->

## What was deferred

<!-- Concrete: file paths, function names, // TODO comments, deferred
sections of a spec doc. Link them. -->

- `path/to/file.java:LINE` — …
- TOURNAMENT.md §<section> — "deferred for v1"

## When the debt was incurred

<!-- Date or PR / commit. The "why" at the time:
- Time pressure ("ship before the demo")
- Missing dependency ("waiting on the auth schema change")
- Unclear requirement ("product decision deferred to next quarter")
- Scope cap ("v1 explicitly out of scope") -->

## Symptoms / risk if not paid

<!-- What goes wrong if this stays as-is:
- Future feature X is blocked
- Performance degrades at scale Y
- Onboarding new engineers takes longer
- Bugs of class Z keep recurring
- Security exposure (file a security report instead if active)

Be specific. "Code is messy" is not a symptom; "any change to format X
requires editing 4 files" is. -->

## Suggested pay-down

<!-- High-level approach to fix it. Doesn't have to be the final design,
just enough that someone can pick this up cold. -->

## Cost to keep vs cost to fix

<!-- Honest trade-off table — helps with prioritisation. -->

| | Effort | Value | Risk |
| --- | --- | --- | --- |
| Keep as-is | 0 | 0 | <ongoing cost> |
| Pay down now | <S/M/L> | <unblocks X / Y> | <chance of regression> |

## Acceptance criteria

- [ ] TODO comments / workarounds removed.
- [ ] Deferred section of the spec doc closed or updated.
- [ ] Existing tests still pass; regression test added if there's a
      surface area that could break.
- [ ] Follow-up issues created for any partial pay-down.

## Related

- Original debt source: # / PR # / commit SHA
- Blocks: #
