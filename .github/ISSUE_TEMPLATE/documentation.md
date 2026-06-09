---
name: Documentation
about: Missing, wrong, outdated, or confusing documentation
title: "docs: <short description>"
labels: ["documentation", "needs-triage"]
assignees: []
---

## Summary

<!-- One sentence: what document / section is the problem, and what kind
of problem it is (missing / wrong / outdated / unclear). -->

## Type

- [ ] Missing — documentation does not exist
- [ ] Wrong — documentation contradicts the code
- [ ] Outdated — was correct, has since drifted
- [ ] Unclear — technically correct but reads ambiguously
- [ ] Onboarding gap — new engineers consistently get stuck here

## Location

- File: `path/to/doc.md` (or "no doc exists for this")
- Section / heading: §<name>
- Line / anchor: line N / `#anchor-id`

## Current text (if any)

<!-- Quote the offending passage. Don't paraphrase — copy the exact text so
the reviewer can see what's actually written. -->

> <paste current text>

## What's wrong / missing

<!-- Be specific. "This is confusing" is not actionable; "the table lists
ACCEPTED but the code returns CONFIRMED" is. -->

## Suggested replacement (optional)

<!-- If you already know what the docs should say, draft it here. Frees the
reviewer from guessing your intent. -->

> <proposed text>

## Reader context

<!-- Who reads this doc? The answer informs the level of detail to add:
- New engineers onboarding (assume zero prior context)
- Module owner doing a refresh
- Operator running the system in production
- External API consumer -->

## Acceptance criteria

- [ ] Doc updated and matches current code behaviour.
- [ ] Examples / code snippets in the doc still run as written.
- [ ] Linked from a sensible place (table of contents, sibling doc, README).
- [ ] Any related diagram updated (mermaid sequence / actor diagrams).

## Related

- Code referenced: `path/to/file.java`
- Related issue: #
