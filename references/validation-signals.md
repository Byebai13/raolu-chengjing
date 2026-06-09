# Validation Signals

Use this reference after recommending or making a durable improvement.

## Validation Principles

A capability improvement is not complete until it has an observable signal.
Avoid saying "future runs should be smoother" without a concrete check.

Good validation answers three questions:

1. Is the preferred path now available?
2. Does a minimal real task use or detect that path?
3. Is the fallback behavior still clear when the preferred path is unavailable?

## Tool Installation Checks

For installed tools, prefer direct command checks:

```bash
which <tool>
<tool> --version
```

If the tool has multiple binaries, check each one the workflow needs.

## Workflow Checks

For skill or runbook updates, verify that the next run can answer:

- what prerequisite was checked
- whether the preferred path was available
- what fallback was used, if any
- why that fallback was acceptable

## Runtime Checks

For code-level detection, verify:

- tests cover preferred path and fallback path when practical
- logs or trace output name the selected path
- errors mention missing requirements clearly
- the fallback remains deterministic and reviewable

## Repository Checks

If repository files changed, run the relevant project checks:

- formatter
- lint
- unit tests
- integration smoke test
- sample command that exercises the workflow

If a check cannot run because the environment lacks a dependency, report that as
a remaining setup gap instead of treating validation as complete.

## Negative Validation

Sometimes the right validation is proving that no durable change is needed.

For a `skip` decision, record:

- why the detour is unlikely to recur
- why the fallback cost is acceptable
- what evidence would change the decision later
