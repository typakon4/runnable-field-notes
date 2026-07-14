# Verification checklist

The agent wrote something. That is not the same as the task being done.

## Before declaring success

- [ ] Re-read the Task Contract and acceptance criteria.
- [ ] Inspect the changed-file list and confirm scope did not drift.
- [ ] Run the narrowest meaningful automated check available.
- [ ] Run a manual/read-back check where automation cannot prove the requested behavior.
- [ ] Check the diff for accidental formatting, secrets, generated garbage, or unrelated edits.
- [ ] State exactly what could not be verified and why.
- [ ] State the rollback path for approved changes.

## Required compact handoff

```text
Task:
Decision and execution shape:
What changed:
Changed files:
Verification commands and actual results:
Manual checks:
What did not run / remaining risk:
Rollback:
Next step:
```

## Stop condition

After the accepted change is verified and the handoff is written, stop. A new outcome needs a new Task Contract.
