# Task Contract template

Use this for material implementation, debugging, review, or refactor work. Do not add it as ceremony to a low-risk one-line fix.

```text
Decision: DO / SIMPLIFY / DEFER / DO NOT DO
Execution: single agent / bounded swarm / read-only research / no agent
Model + effort: <only if your runtime exposes it>
Why: <one concrete sentence>

Task:
<what must change>

Non-goals:
<what must not change>

Assumptions:
- <assumption that materially affects the result>

Approval blockers:
- <auth, payment, deployment, migration, deletion, external account, dependency, or config change>

Acceptance criteria:
- <observable condition>
- <observable condition>

Verification:
- <exact narrow command, test, manual check, or read-back>

Handoff must include:
- changed files;
- commands actually run and outcomes;
- remaining risk or blocker;
- rollback / next step.
```

## Minimality screen

Before implementation, ask:

1. Does this need to exist?
2. Can it be deleted, simplified, or reused?
3. Does the standard library solve it?
4. Is a native platform feature enough?
5. Is an installed dependency enough?
6. Is a small local diff enough?
7. Only then: write the smallest reliable change.
