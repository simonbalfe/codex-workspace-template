# Codex workspace

This repository is the central context and launch point for Codex work.

## Routes

- Code repositories: `obsidian/systems/codex/repositories.md`
- External systems and tools: `obsidian/systems/codex/external_tools.md`
- Authentication policy: `obsidian/systems/codex/authentication.md`
- Workspace architecture: `obsidian/systems/codex/workspace.md`
- All other knowledge: `obsidian/index.md`
- Codex configuration and skills: `.codex/`
- Obsidian editing rules: `.codex/obsidian/`

Resolve live code under `$REPOS_ROOT`, then read the repository's local `AGENTS.md` and inspect its source before changing it. Live repositories and external systems are authoritative for current state.

## Rules

- Treat this clone as an independent workspace.
- Read `.codex/context/layout.md` before changing workspace structure.
- Read `.codex/obsidian/shared.md` and `.codex/obsidian/routing.md` before modifying `obsidian/`.
- Read `.codex/rules/typescript.md` before persistent TypeScript work.
- Read `.codex/rules/python.md` before persistent Python work.
- Never commit credentials, authentication state, sessions, logs, caches, generated files, or transient application state.
- Require explicit approval before creating, updating, sending, publishing, or deleting external data.
- Verify repository behavior from source and call sites.
- Save durable context only when explicitly requested.
