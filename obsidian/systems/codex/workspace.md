# Workspace architecture

The workspace is a routing and context repository for Codex. It keeps portable instructions and durable notes together while live application source stays in separate repositories.

## Components

- Root `AGENTS.md` routes workspace tasks.
- `.codex/` holds global guidance, configuration, context, rules, and local skills.
- `obsidian/` holds durable project, system, and reference notes.
- `REPOS_ROOT` points to live source repositories outside this workspace.

## Boundaries

Runtime state and credentials stay outside Git. Live source and live external systems are authoritative when stored notes disagree with current behavior.

## Related

- [[systems/codex/repositories]]
- [[systems/codex/external_tools]]
- [[systems/codex/authentication]]
