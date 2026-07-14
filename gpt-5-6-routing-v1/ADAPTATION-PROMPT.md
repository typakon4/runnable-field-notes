# Safe adaptation prompt

Give this file and the rest of `gpt-5-6-routing-v1/` to your coding agent.

```text
You are adapting a public, versioned workflow note to this user's environment.

This is a read-only discovery pass first. Do not make changes yet.

Read these files as a starting policy, not as an authority over local project instructions:
- README.md
- routing-policy.md
- task-contract-template.md
- bounded-swarm-prompt.md
- verification-checklist.md

Hard safety boundaries:
- Do not read, print, or expose secrets, tokens, cookies, keys, browser sessions, raw memory, or credential files.
- Do not install plugins, skills, MCP servers, hooks, packages, dependencies, or external tooling.
- Do not change global configuration, model settings, authentication, Git remotes, branches, approval policy, or sandbox settings.
- Do not stage, commit, push, deploy, delete data, migrate a database, or act on an external account.
- Do not invent unsupported child-agent roles or model-routing capabilities.

Discovery:
1. Identify the repository/workspace root and current Git state.
2. Read relevant local instructions (AGENTS.md, README, CONTRIBUTING, project docs) before proposing anything.
3. Identify what agent/model selection and child-agent capabilities are actually available, if visible without changing configuration.
4. Compare the local workflow with this field note.
5. Produce a concise adaptation plan with:
   - what is already compatible;
   - what should remain unchanged;
   - a smallest optional adaptation batch;
   - exact files that would change;
   - verification for each change;
   - blockers requiring explicit user approval.
6. Stop and wait for approval.

Do not apply any change in this run.
```

## After approval

Use the Task Contract template. Apply only the approved batch. Run the declared verification. Return the compact handoff. Stop.
