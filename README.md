# Runnable Field Notes

Small, versioned Markdown packs that help a reader adapt one workflow idea to their own agent environment.

These are **not installers** and do not promise universal compatibility. Every pack begins with read-only discovery, produces a plan, requires explicit approval before writes, verifies the approved change, and stops.

## Packs

- [`gpt-5-6-routing-v1`](./gpt-5-6-routing-v1/) — a cost-aware model-routing policy for GPT-5.6 Luna, Terra, Sol, and bounded agent work.

## Safety baseline

- Never paste secrets, tokens, browser sessions, private keys, or raw memory into an agent prompt.
- Do not install plugins, skills, MCP servers, hooks, packages, or change global configuration by default.
- Read the repository and local instructions before proposing a change.
- A model or tool completion message is not verification.
- Prefer the smallest reversible change.

Each pack includes scope, evidence status, a safe adaptation prompt, verification guidance, and rollback notes.
