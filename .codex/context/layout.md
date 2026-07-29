# Workspace layout

The repository root is a private or public Git repository containing portable Codex instructions and durable context.

```text
<repository-root>/
├── AGENTS.md
├── .codex/
│   ├── AGENTS.md
│   ├── config.toml
│   ├── context/
│   ├── obsidian/
│   ├── rules/
│   └── skills/
└── obsidian/
```

## Authority

- `AGENTS.md` routes work started from the workspace.
- `.codex/` contains the isolated Codex profile, skills, rules, and configuration.
- `.codex/obsidian/` contains rules for the knowledge graph.
- `obsidian/` contains durable knowledge and context.
- Live repository source and live external systems remain authoritative for current state.

## Machine setup

- Set `CODEX_HOME` to `<repository-root>/.codex`.
- Set `REPOS_ROOT` to the external directory containing live code repositories.
- Export both values through the machine shell.
- Keep credentials outside Git.

## Runtime boundary

Authentication, sessions, history, databases, logs, caches, generated files, plugin binaries, and editor state are runtime data and must remain untracked.
