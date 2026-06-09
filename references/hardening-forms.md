# Hardening Forms

Use this reference when choosing the smallest durable form for a capability gap.

## Decision Matrix

| Situation | Preferred form | Avoid |
|---|---|---|
| Common system command missing | `install_tool` + `skill_preflight` | Creating a new skill |
| Workflow discovers prerequisites too late | `skill_preflight` | Repeating the same fallback explanation |
| Runtime can choose between fast and portable paths | `runtime_detection` | Silent implicit fallback |
| Useful command sequence, but not frequent enough for code | `runbook_or_solution_note` | Overengineering |
| Independent repeated workflow with no nearby skill | `new_skill_candidate` | Stuffing unrelated logic into an existing skill |
| One-off, low value, or unstable input | `skip` | Capability churn |

## Forms

### `install_tool`

Use when the main gap is a missing local command or system dependency.

Before recommending installation, identify:

- why the tool is the natural path
- what workflows would benefit
- what command verifies the installation
- whether there is a portable fallback

Do not install without explicit user approval.

### `skill_preflight`

Use when a skill or workflow should check prerequisites earlier.

A good preflight names:

- required commands or files
- optional commands and their fallback behavior
- what the agent should do if the prerequisite is missing
- how to report the chosen path

### `runtime_detection`

Use when repository code should select a path based on actual environment
capabilities.

Detection should be visible. The runtime should record whether it used the
preferred path or fallback and why.

### `runbook_or_solution_note`

Use when the solution is useful but does not justify code or a skill change.

A good runbook includes:

- the symptom or trigger
- the command sequence
- expected output
- when not to use it
- the verification signal

### `new_skill_candidate`

Use this sparingly. A new skill is justified only when:

- the workflow is repeated or clearly high value
- it has a stable trigger pattern
- existing skills or runtime modules are not close
- the skill can stay concise and reusable
- it has a clear output contract

If the proposed skill is mostly a preflight for an existing workflow, update the
existing skill instead.

### `skip`

Skipping is a valid decision. Use it when the improvement would create more
maintenance than value.

When skipping, still name the reason:

- one-off
- low value
- unstable input
- already covered
- too broad for the evidence
- requires user credential or policy decision
