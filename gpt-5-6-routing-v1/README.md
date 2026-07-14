# GPT-5.6 routing policy — Runnable Field Note

**Version:** v1
**Last reviewed:** 2026-07-10
**Status:** starting policy, not a universal benchmark prescription

This pack helps you adapt a model-routing policy for work that moves through an agent, a coding environment, and a durable project record.

It accompanies the article **“Stop Defaulting to Sol.”** https://x.com/typakon4/status/2077158316501848168

## The operating idea

> The default is not a model. It is an escalation policy.

Route work according to reversibility, ambiguity, blast radius, and required verification—not brand loyalty or a vague feeling that a task looks hard.

## What is in this pack

| File | Purpose |
|---|---|
| [`routing-policy.md`](./routing-policy.md) | The human-readable Luna / Terra / Sol / Ultra policy. |
| [`task-contract-template.md`](./task-contract-template.md) | A compact way to bound a material task before execution. |
| [`bounded-swarm-prompt.md`](./bounded-swarm-prompt.md) | Optional one-writer / read-only-explorer execution shape. |
| [`verification-checklist.md`](./verification-checklist.md) | Evidence gate before declaring work complete. |
| [`ADAPTATION-PROMPT.md`](./ADAPTATION-PROMPT.md) | The file to give your own agent first. |

## What this does not do

- It does not install anything.
- It does not give your agent access to tools or credentials.
- It does not promise per-child model routing; your runtime may choose one model for an entire run.
- It does not claim Luna, Terra, Sol, or Ultra is universally best.
- It does not replace project-local instructions or human review.

## How to use it

1. Read [`ADAPTATION-PROMPT.md`](./ADAPTATION-PROMPT.md).
2. Give that file, plus this directory, to your agent.
3. Let it perform **read-only discovery only**.
4. Review its adaptation plan.
5. Explicitly approve a small, reversible batch—or decline it.
6. Require real verification and a compact handoff.

## Provenance and limitations

This pack is a personal operating policy derived from a real Hermes → local Codex → Git-backed vault workflow. The native-subagent proof in that environment demonstrated child threads on a deliberately tiny task. It does **not** prove multi-agent work is faster or better for every task or every runtime.

For benchmark context, see:

- [OpenAI GPT-5.6](https://openai.com/index/gpt-5-6/)
- [Artificial Analysis GPT-5.6 benchmarks](https://artificialanalysis.ai/articles/gpt-5-6-has-landed)
- [Artificial Analysis Coding Agent Index](https://artificialanalysis.ai/agents/coding-agents)

## Rollback

This pack does not make changes by itself. For any approved adaptation, require the agent to name the exact changed files and a rollback method in its final handoff.
