# Authentication

Credentials belong in the operating system keychain, a secret manager, or untracked environment variables.

## Rules

- Never commit keys, tokens, passwords, cookies, sessions, or OAuth exports.
- Document variable names and setup locations, not secret values.
- Prefer short-lived and least-privilege credentials.
- Revoke and rotate any credential that enters Git history.
- Verify authentication with commands that do not print secret material.

## Related

- [[systems/codex/workspace]]
- [[systems/codex/external_tools]]
