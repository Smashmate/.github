---
name: Spike / research
about: Time-boxed investigation to answer an open question before committing to implementation
title: "spike: <question being investigated>"
labels: ["spike", "needs-triage"]
assignees: []
---

## Summary

<!-- One sentence: what question this spike answers. Spikes are
question-shaped, not solution-shaped. If you already know the answer, file
a feature / improvement / refactor instead. -->

## Question

<!-- The exact thing you want to know after this spike. Examples:
- "Can we run the bracket generator off the request thread without losing
  the transactional standings recompute guarantee?"
- "What's the realistic write throughput of the cancellation cascade at
  2k registrations?"
- "Should the tournament-invitation token-link signup flow reuse the
  existing OIDC scaffolding, or is a dedicated path simpler?"

A single sentence ending in a question mark. -->

## Why this needs investigation now

<!-- What downstream work is blocked or at risk without the answer:
- Feature X can't be sized without this.
- The architecture choice has a high reversal cost.
- A scale risk we suspect but haven't measured. -->

## Time box

<!-- Calendar days, not "until done." Spikes that go indefinite drift into
the "small implementation" category and lose their value as research.
Default: 2 days. -->

- Time box: __ days
- Hard stop: YYYY-MM-DD

## Approach

<!-- How the investigation will run. Doesn't have to be exhaustive — the
spike will probably change direction once findings start coming in. -->

1. Read / measure / prototype …
2. Compare A vs B in <benchmark>
3. Sketch the smallest end-to-end test that proves / disproves the
   hypothesis.
4. Write up findings.

## Deliverables

<!-- What the spike produces (NOT production code). Examples:
- A decision memo in `docs/decisions/<topic>.md`
- A benchmark notebook / script in `scratch/`
- A throwaway prototype branch with comments
- Updated estimates / sizing on the parent feature

The PR that lands the deliverable should NOT contain production code paths.
If real code emerges, file a follow-up feature / improvement issue. -->

- [ ] Decision memo / ADR
- [ ] Benchmark numbers
- [ ] Throwaway prototype branch / link
- [ ] Updated estimate on parent issue #

## Acceptance criteria

- [ ] Question is answered (or explicitly marked "still unknown, here's
      why and what to try next").
- [ ] Recommendation lands in the deliverable doc.
- [ ] Parent issue updated with the new information.
- [ ] If the spike produces production-ready code, a follow-up feature
      issue is filed and the prototype is deleted.

## Related

- Parent feature: #
- Related research: #
