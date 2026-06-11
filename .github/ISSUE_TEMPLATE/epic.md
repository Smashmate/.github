---
name: Epic
about: A large body of work that groups multiple issues toward one outcome
title: "epic: <short outcome-shaped description>"
labels: ["epic", "needs-triage"]
assignees: []
---

## Summary

<!-- One or two sentences: the outcome this epic delivers and who it's for. An
epic is an umbrella that tracks many child issues toward a single goal. If the
work is one shippable change, file a feature / improvement instead. -->

## Goal / outcome

<!-- The end state in user / business terms — not the tasks. e.g. "Facility
owners can run a full padel tournament — create, register, seed, play, settle —
without touching the database." -->

## Success metrics

<!-- The few signals that tell us it worked, and how each is measured. -->

- <metric> — baseline __ → target __ (source: <dashboard / query>)

## Scope

<!-- Capabilities across surfaces (server / web admin / mobile), and the key
non-goals that stop it sprawling. -->

- **In:** …
- **Out:** …

## Child issues

<!-- The tracking spine: a GitHub task list of the issues that make up the
epic. Checked items render as live progress. File each as feature / improvement
/ spike / bug and link it here. -->

- [ ] #
- [ ] #

## Milestones / phases

<!-- The intended sequencing, and any gating between phases (e.g. "Phase 2
blocked until the migration in #__ ships to prod"). Omit if the child list
above already makes the order obvious. -->

## Dependencies & risks

<!-- Cross-repo blockers, external dependencies, or anything to settle with a spike first. Omit if none. -->  
- …

## Acceptance criteria

- [ ] All child issues closed (or deferred to a follow-up epic).
- [ ] Success metrics measured and at/over target.
- [ ] User-facing surfaces and docs / release notes updated.

## Related

- Parent / roadmap: #
- Spec / PRD: `.features/<area>/<file>.md`
