# Fallback Review

Use this reference when reconstructing what happened in an agent trace.

## Core Question

The central question is:

> The agent tried to take one path, could not take it, and took another. Does
> that reveal a reusable capability gap?

This is different from ordinary debugging. A bug asks "why did this fail?" A
capability-gap review asks "what missing condition caused the agent to take a
less direct path, and should that condition be improved for future runs?"

## Evidence To Extract

For each observed detour, capture:

- Intended path: command, library, existing workflow, adapter, API, or route the agent wanted to use.
- Missing layer: system tool, dependency, credential, preflight, runtime detection, data source, permission, or project convention.
- Fallback path: what the agent actually did instead.
- Cost: slower execution, worse output quality, unreliable parsing, more manual review, longer trace, or repeated setup noise.
- Scope: one file, one project, one user environment, or a repeatable workflow class.

## Common Detour Shapes

### Missing System Tool

Example: the agent wanted `pdfinfo` or `pdftotext`, but Poppler was not
installed, so it wrote a Python extraction script.

Preferred decision: usually `install_tool` plus a preflight in the relevant
workflow. This does not usually justify a new skill.

### Missing Library

Example: the agent wanted a parser or SDK, but the project did not have that
dependency.

Preferred decision: add the dependency only if it belongs in the project. If the
library is only useful for one temporary task, prefer a one-off fallback or a
short runbook.

### Missing Preflight

Example: the workflow assumes a tool exists, then discovers the missing tool
mid-task.

Preferred decision: update the nearest skill or runbook to check prerequisites
before expensive work starts.

### Missing Runtime Detection

Example: code could use a fast native tool when available and fall back to a
portable implementation when it is not, but the choice is not explicit.

Preferred decision: add detection and logging in runtime code so future traces
show the chosen path clearly.

### Missing Credential Or Permission

Example: the agent attempts an API path, discovers missing auth, then falls back
to browser scraping or manual instructions.

Preferred decision: do not write credentials. Record the gating requirement,
ask for user action when needed, and only add preflight checks or clearer error
messages.

## Repeatability Test

A detour is worth improving when at least one of these is true:

- It has happened more than once.
- It affects a high-value recurring workflow.
- The same missing condition can be detected cheaply.
- The fallback materially lowers quality or reliability.
- The fix is small and has clear verification signals.

A detour is usually not worth improving when:

- It was a one-off task.
- The input pattern is unstable.
- The fallback was cheap and reliable.
- The fix would introduce a second source of truth.
- The proposed improvement is broader than the observed gap.
