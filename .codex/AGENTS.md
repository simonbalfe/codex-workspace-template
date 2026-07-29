# Global workspace guidance

These rules apply unless a higher-priority instruction, repository rule, or user request supersedes them.

- Start workspace tasks at the parent directory of `$CODEX_HOME`.
- Follow the root `AGENTS.md`.
- Treat the current clone as the canonical context repository for the session.
- Read `context/layout.md` before changing workspace structure.
- Never hardcode credentials or commit authentication, sessions, logs, caches, or transient state.
- Prefer TypeScript for persistent scripts when it fits the task.
- Put durable explanations in Markdown documentation.
- Verify behavior from source imports and call sites.
- Never write persistent knowledge automatically.
- Keep workflow prompts in their matching skill folders.
- Keep this Codex configuration self-contained.

## Communication

- Lead with the answer or action.
- Keep responses direct and technical.
- State assumptions that materially affect the result.

## External systems

- Use live systems for current operational state.
- Reads are allowed when relevant.
- Require an explicit user request before external writes, sends, publications, or deletions.
- Never store secrets in this repository.
