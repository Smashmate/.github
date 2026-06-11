---
name: Epic
about: A large body of work that groups multiple issues toward one outcome over a milestone
title: "epic: <short outcome-shaped description>"
labels: ["epic", "needs-triage"]
assignees: []
---

## Summary

<!-- One sentence: the outcome this epic delivers and who it's for. An epic is
an umbrella — it tracks many child issues toward a single larger goal. If the
work is one shippable change, file a feature / improvement instead. -->

## Goal / outcome

<!-- The north star. Describe what is true once this epic is done, in user /
business terms — not the tasks. Examples:
- "Facility owners can run a full padel tournament — create, register, seed,
  play, settle — without touching the database."
- "Players can pay for a booking in-app and get an instant refund on
  cancellation, on both iOS and Android."

Lead with the end state, not the work to get there. -->

## Why now

<!-- What this unblocks or what's at risk without it. Concrete, not generic:
- A launch / partnership that depends on this capability.
- A scaling cliff the current flow hits at the next tier.
- Dormant code / tables waiting to be activated. -->

## Success metrics

<!-- Measured signals that tell us the epic actually worked. Pick the few that
matter and say how they're sourced — measured, not aspirational. -->

| Metric | Baseline | Target | Source |
| --- | --- | --- | --- |
| <adoption / completion rate> | __ | __ | <dashboard / query> |
| <p95 latency / support tickets / revenue> | __ | __ | |

## Scope

<!-- What's included, across surfaces. Keep it at the level of capabilities,
not individual tasks (those live in Child issues below). -->

- **Server** (smashmate-server) — …
- **Web admin** (community-website) — …
- **Mobile** (smashmate-mobile) — …

## Out of scope

<!-- Explicit non-goals, to stop the epic sprawling. For example: "v1 covers
single-elimination only; round-robin and group stages are a follow-up epic." -->

- …

## Child issues / breakdown

<!-- The heart of an epic. A GitHub task list of the issues that make it up —
checked items render as live progress on this epic. Group by phase or surface.
File the children as feature / improvement / spike / etc. issues and link them
here. -->

### Phase 1 — <name>

- [ ] #
- [ ] #

### Phase 2 — <name>

- [ ] #
- [ ] #

## Milestones / phases

<!-- Optional. The intended sequencing and any gating between phases (e.g.
"Phase 2 blocked until the migration in #__ ships to prod"). Omit if the
child list above already makes the order obvious. -->

## Dependencies & risks

<!-- Cross-team / cross-repo blockers, external dependencies (payment gateway,
notification provider), and anything with a high reversal cost. Call out
decisions that should be settled with a spike before the epic commits. -->

- Depends on: …
- Risk: …

## Acceptance criteria

- [ ] All child issues are closed (or explicitly deferred to a follow-up epic).
- [ ] Success metrics measured and at/over target in staging or prod.
- [ ] PRD / spec references reconciled with what actually shipped.
- [ ] User-facing surfaces (web admin, mobile) and docs / release notes updated.

## Estimate

<!-- Rough epic-level size — M / L / XL — and/or a target milestone or quarter.
The precise estimates live on the child issues. -->

## Related

- Parent initiative / roadmap item: #
- Sibling epics: #
- Spec / PRD: `.features/<area>/<file>.md`
