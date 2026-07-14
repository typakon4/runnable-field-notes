# Routing policy

This is a starting policy. Adapt it to the models, tools, limits, and risk boundaries you actually have.

## First: route the task, not the vibe

Use the smallest model/effort that can safely satisfy the declared acceptance criteria. Escalate when the cost of a wrong answer exceeds the cost of better judgment.

## Luna — intake lane

Use for work that is broad, cheap, and reversible:

- source triage, deduping, tagging, and first-pass classification;
- small explanations and transformations;
- draft alternatives;
- narrow low-blast-radius edits with easy verification.

**Do not use as final authority** for a high-consequence decision merely because it is cheap.

## Terra — coordination lane

Use when the work needs careful synthesis or bounded cross-file judgment:

- a limited source pack becoming a plan or durable note;
- review against declared acceptance criteria;
- multi-file implementation planning;
- reconciling competing evidence or handoffs.

## Sol — expensive ambiguity lane

Use when a cheaper attempt failed a declared gate, or when the task has high consequence:

- unfamiliar repository or architecture;
- migration, security-sensitive work, or data-loss risk;
- a weird bug after the obvious path failed;
- an architecture trade-off that needs deeper exploration.

## Ultra / multi-agent work — project decision

Use only for a bounded task with independent workstreams, a budget, a final verifier, and a stopping condition.

Do not treat parallelism as proof of progress.

## Escalation questions

Before escalating, ask:

1. Is this task reversible and easy to verify?
2. Does it cross files, systems, or trust boundaries?
3. Is the problem ambiguity, or only missing information that can be inspected cheaply?
4. Did the lower-cost attempt fail a specific acceptance criterion?
5. Is the cost of another cheap attempt now higher than a better attempt?

If you cannot answer these, do read-only discovery before choosing a bigger model.
