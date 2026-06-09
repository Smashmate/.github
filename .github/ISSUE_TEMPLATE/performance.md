---
name: Performance / scale
about: A specific performance or scalability problem with measurable targets
title: "perf: <short description>"
labels: ["performance", "needs-triage"]
assignees: []
---

## Summary

<!-- One sentence: what's slow / scaling poorly, and on what workload. -->

## Workload affected

<!-- The shape of the traffic / data that triggers the problem. Be concrete:
- "Listing tournaments at a facility with >500 historical rows"
- "Cancellation cascade on a tournament with 2k registrations"
- "Self-register burst from 30+ concurrent clients on the last spot" -->

## Current baseline

<!-- Measured, not estimated. Include the measurement method. -->

| Metric | Value | Source |
| --- | --- | --- |
| p50 latency | __ ms | <log / dashboard / benchmark> |
| p95 latency | __ ms | |
| p99 latency | __ ms | |
| Throughput  | __ req/s | |
| DB query count per request | __ | |
| Memory peak | __ MB | |

Reproduction harness: <link to script / JMeter file / load profile>

## Target

<!-- What "good enough" looks like. Without a target, perf issues never close. -->

| Metric | Target | Why this number |
| --- | --- | --- |
| p95 latency | __ ms | UX threshold / SLA / parity with similar endpoint |
| Throughput  | __ req/s | peak hour usage * headroom factor |

## Suspected bottleneck

- [ ] N+1 query
- [ ] Missing / wrong index
- [ ] In-memory aggregation that belongs in SQL
- [ ] Lock contention (row / table / advisory)
- [ ] Serialization / DTO mapping
- [ ] Network round-trips
- [ ] External call (notification provider, payment gateway)
- [ ] GC pressure / heap sizing
- [ ] Unknown — need profiling first

## Investigation done so far

<!-- Profiler runs, EXPLAIN ANALYZE output, JFR flamegraphs, log
correlation. Paste excerpts here; full data in linked artifacts. -->

## Proposed approach

<!-- High-level. Doesn't have to be the final fix — just what to try first.
If unknown, file a spike instead. -->

## Risk if not addressed

<!-- What breaks at the next scale tier. "Page times out", "request queue
backs up", "DB CPU saturates at peak." -->

## Acceptance criteria

- [ ] Baseline metric measured before the change.
- [ ] Target metric measured after the change in the same harness.
- [ ] Regression test or load test added to CI / nightly.
- [ ] No correctness regression — all existing tests still pass.
- [ ] Observability surface (dashboard / alert) updated to watch the
      metric going forward.

## Estimate

<!-- S / M / L -->

## Related

- Profile / flamegraph: <link>
- Adjacent perf work: #
- Originating user report: #
