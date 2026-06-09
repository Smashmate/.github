---
name: Feature
about: Propose a new user-facing capability or a new module that doesn't exist yet
title: "feat: <short imperative description>"
labels: ["feature", "needs-triage"]
assignees: []
---

## Summary

<!-- One or two sentences. Who can do what after this ships, and on which surface (web admin, mobile, API only)? -->

## Motivation

<!-- Why now? Concrete use cases, not generic value statements. List 2–4 real
scenarios that this feature unblocks. -->

- Use case 1 — …
- Use case 2 — …
- Use case 3 — …

<!-- If this activates dormant code (e.g. a table that already exists but nothing
populates), name that here. -->

## Out of scope for this iteration

<!-- What's explicitly NOT included. Helps prevent scope creep during review.
For example: "v1 ships backend + admin UI only; mobile inbox lands in a
follow-up issue." -->

## PRD / spec reference

<!-- Link to the product spec doc, e.g. .features/<area>/<spec>.md, plus
section anchors for the specific behaviour. If there is no PRD, say so and
this issue itself becomes the spec. -->

- Spec: `.features/<area>/<file>.md`
- Sections: §X (lifecycle), §Y (authorization)

## Actor diagram

```mermaid
flowchart LR
    Actor1([Actor — role])
    Actor2([Actor — role])

    subgraph Surface[REST surface]
        Endpoint1[POST /api/...]
        Endpoint2[GET /api/...]
    end

    Actor1 -->|action| Endpoint1
    Actor2 -->|action| Endpoint2
```

## Sequence diagram

<!-- One sequence diagram per major flow (send, accept, decline, expire, etc).
Use mermaid sequenceDiagram. Mind the gotchas: no semicolons inside
messages — mermaid treats them as statement terminators. -->

```mermaid
sequenceDiagram
    autonumber
    actor Caller
    participant API
    participant Service
    participant DB

    Caller->>API: REQUEST
    API->>Service: call(...)
    Service->>DB: SELECT / INSERT / UPDATE
    Service-->>API: result
    API-->>Caller: response
```

## Proposed flows

### Flow A — <name>

**Endpoint**: `POST /api/...`  — tier <1/2/3>, `@RolesAllowed(...)` + `@FacilityOwner` (if applicable).

**Request body**:

```json
{
  "field": "value"
}
```

**Service flow**:

1. Validate …
2. Lock / pre-check …
3. Persist …
4. Side effects (notification, recompute, etc) …
5. Return …

### Flow B — <name>

<!-- Repeat the same shape for every distinct flow. -->

## Authorization

| Operation | Endpoint | Tier | Annotations |
| --- | --- | --- | --- |
| <op>      | <path>   | 1 / 2 / 3 | `@RolesAllowed(...)` + `@FacilityOwner` (if tier 1) |

## Schema impact

<!-- Liquibase migrations needed? New columns / tables / constraints / indexes?
If none, say "no migration — existing schema covers this." -->

- [ ] No migration required
- [ ] Migration required — describe:

```sql
-- new column / table / constraint
```

## Frontend changes

### Web admin

- [ ] …

### Mobile

- [ ] …

## Acceptance criteria

- [ ] Happy path works end-to-end through REST.
- [ ] Authorization rejections covered (tier mismatch, cross-facility, cross-resource).
- [ ] Concurrency edges considered (capacity races, double-promotion, etc).
- [ ] Cucumber scenarios added in `<feature-file>.feature` for every transition + rejection.
- [ ] PRD references in this issue still match the implementation.

## Estimate

<!-- S / M / L / XL. Optional rough hour or day range. -->

## Related

- Sibling issue: #
- Activates: …
- Blocks / blocked by: #
