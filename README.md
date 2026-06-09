# Raolu Chengjing

Raolu Chengjing, or **绕路成径**, is a Codex skill for turning agent fallbacks
into capability decisions.

When an agent wants to use a tool, dependency, workflow, or runtime path but has
to detour through a temporary workaround, the trace often reveals a useful
question: should this detour become a durable capability improvement?

This repository is arranged for public sharing:

```text
SKILL.md
agents/openai.yaml
references/
examples/
```

The repository root is the actual Codex skill directory. The skill invocation
name is `raolu-chengjing`.

## 中文介绍

很多 agent 任务不是“不会做”，而是“会做，但路不顺”。

比如它本来想调用一个成熟命令、依赖、工作流或本地 runtime，但当前环境里没有，于是临时写脚本、换库、改流程绕过去。任务最后可能也完成了，但下次遇到同类任务，还是会重复绕路。

**绕路成径** 解决的就是这个问题。它不是让你把每个缺包都装上，也不是把每次失败都包装成一个新 skill，而是帮你从 agent trace 里判断：这次 fallback 到底只是一次性绕路，还是暴露了一个值得长期补齐的能力缺口。

它会把一次绕路拆开看：agent 原本想走哪条路径，缺的是系统工具、依赖、凭证、preflight、runtime detection 还是本地数据；它最后用了什么 fallback；这个 fallback 带来了多少时间、质量、稳定性或 trace 噪音成本；这个问题以后会不会在高价值工作流里反复出现。

最后它会帮你选择最小补齐形式：是安装一个工具，补一条 skill preflight，在 runtime 里增加 detection，写一份 runbook，还是判断为不值得修。真正需要新建 skill 的情况反而很少，只有当这个流程独立、稳定、重复，而且现有能力都不接近时，才应该升级成新的 skill。

换句话说，绕路成径关注的不是“这次怎么救回来”，而是“这条临时绕路要不要修成下一次能直接走的路”。

## What It Does

- Reconstructs what path the agent originally tried to take.
- Identifies the missing layer: system tool, library, credential, preflight, runtime route, or data source.
- Evaluates whether the detour is repeated, high value, or cheaply detectable.
- Checks whether an existing skill, runbook, runtime module, or adapter already covers the gap.
- Chooses the smallest durable form: `install_tool`, `skill_preflight`, `runtime_detection`, `runbook_or_solution_note`, `new_skill_candidate`, or `skip`.
- Defines concrete verification signals so the improvement can be checked.

## Why This Exists

Agent traces contain more than errors. They show the paths the model naturally
wanted to take and the missing conditions that forced it to detour.

If those detours are ignored, the same workarounds repeat. If every detour is
over-packaged, the system gains unnecessary skills and maintenance burden. This
skill gives Codex a lightweight review process for deciding what deserves to be
hardened and what should be left alone.

## Quick Start

After installing the skill, run this with an agent trace or fallback description:

```text
Use $raolu-chengjing to audit this agent trace. Identify the intended path, the missing layer, the fallback, the cost of the detour, whether it is likely to repeat, and the smallest durable improvement if one is justified.
```

For Chinese users:

```text
请使用 raolu-chengjing 审查这段 agent trace：还原它本来想走哪条路径，缺的是哪一层，最后用了什么 fallback，这次绕路带来了什么成本，未来是否会重复，以及是否值得沉淀成安装工具、补 preflight、加 runtime detection、写 runbook、新建 skill 候选，或者直接跳过。
```

## Installation

Install from the repository root:

```text
https://github.com/Byebai13/raolu-chengjing
```

The root contains `SKILL.md`, `agents/`, `references/`, and `examples/`, so
installers that expect a skill at repository root can use this repository
directly.

## Repository Contents

- `SKILL.md`: short trigger, workflow, and output contract for Codex.
- `agents/openai.yaml`: UI metadata for the skill.
- `references/fallback-review.md`: how to reconstruct the detour from an agent trace.
- `references/hardening-forms.md`: how to choose the smallest durable improvement.
- `references/validation-signals.md`: how to verify a capability improvement.
- `examples/pdf-poppler-case.md`: example analysis of a Poppler gap in a PDF workflow.

## License

MIT. See [LICENSE](LICENSE).
