# Optional bounded-swarm prompt

Use only if your agent runtime actually supports child agents and the task is large enough to justify review/research separation.

```text
Use native child agents only for this bounded Task Contract.

Before spawning, verify that this runtime supports the requested child-agent type.
If it does not, report the limitation and continue with the smallest supported shape.
Do not invent roles or claim they ran.

Spawn at most:
- one worker: the only writer in this worktree;
- one or two explorers: read-only research or review.

Rules:
- max depth: 1; no recursive spawning;
- explorers must not edit, stage, commit, push, install, deploy, authenticate, or change configuration;
- the worker must not broaden scope beyond the Task Contract;
- one bounded fix pass maximum;
- no external side effects without explicit approval;
- do not treat a child completion message as evidence.

After child work returns:
1. Reconcile findings against the Task Contract.
2. Run the declared verification.
3. Return changed files, actual commands/results, remaining risks, and a compact handoff.
4. Stop.
```

## Do not use this for

- a one-line low-risk edit;
- two writers in the same worktree;
- a task without acceptance criteria;
- “research” that can be answered by reading one file;
- unbounded autonomous loops.
