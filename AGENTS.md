# cc-close-stale

Public Claude Code plugin with one skill, `close-stale` (`skills/close-stale/`). Manifests in `.claude-plugin/`.

## Rules

- Public repo: no personal paths, account names, employer or client names, or secrets in any file.
- The owner's live copy is in `~/.claude/skills/close-stale/`; it also uses private helper tools. This repo holds the generalized version. Port changes by hand and re-scan for private details.
- Validate with `claude plugin validate --strict .` before pushing.

## Current state

- v0.1.0: shuts down stale simulators and stops idle Claude desktop chats (kills the chat's process; no archive, no prompt).
