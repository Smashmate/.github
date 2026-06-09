---
name: Operations / infrastructure
about: CI, deployment, monitoring, runbooks, on-call, environment configuration
title: "ops: <short description>"
labels: ["operations", "needs-triage"]
assignees: []
---

## Summary

<!-- One sentence: what operational gap or improvement this is about. -->

## Category

- [ ] CI / build pipeline
- [ ] Release / deployment
- [ ] Monitoring / alerting / dashboards
- [ ] On-call / runbook
- [ ] Environment configuration (dev / staging / prod parity)
- [ ] Backup / restore / disaster recovery
- [ ] Cost / capacity planning
- [ ] Secrets management
- [ ] Other:

## Current state

<!-- What exists today. Link CI config, runbook entries, dashboards. -->

- Pipeline / config: `.github/workflows/<name>.yml`
- Runbook: <link>
- Dashboard: <link>

## Problem / gap

<!-- What's missing or broken about the current state. Include the
operational pain point: builds take too long, alerts page on noise, the
runbook is outdated, no one knows the failover steps, etc. -->

## Proposed change

<!-- High-level. Don't paste full YAML — that's the PR. -->

## Blast radius

<!-- Who / what is affected during and after the change:
- Engineers (CI changes affect everyone's PR loop)
- Operators / on-call (runbook + alert changes)
- End users (deploy / config changes)
- Costs (infra changes)

Plus the rollback story. -->

| | |
| --- | --- |
| Affected | … |
| Rollback | … |
| Risk of breaking things | low / medium / high |

## Acceptance criteria

- [ ] Pipeline green on `main` after the change.
- [ ] Runbook entry updated (if any procedure changed).
- [ ] On-call rotation notified (if behaviour they handle changed).
- [ ] Cost delta documented if non-trivial.
- [ ] Rollback procedure tested in staging or documented.

## Estimate

<!-- S / M / L -->

## Related

- Related ops change: #
- Triggered by incident: <link to incident report>
