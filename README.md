# Workspace Documentation

This repository is a personal agent workspace. It stores operating rules, identity/user context, and memory conventions so each new session can recover context safely.

## Quick Start

1. If this is first run, read [BOOTSTRAP.md](BOOTSTRAP.md).
2. Read [SOUL.md](SOUL.md) and [USER.md](USER.md).
3. Review [AGENTS.md](AGENTS.md) for session behavior and safety rules.
4. Check recent memory notes in `memory/YYYY-MM-DD.md` (today and yesterday).
5. In direct main sessions only, also read `MEMORY.md`.

## Session Read Order

Use this order at the start of a normal session:

1. [AGENTS.md](AGENTS.md)
2. [SOUL.md](SOUL.md)
3. [USER.md](USER.md)
4. `memory/YYYY-MM-DD.md` (today + yesterday)
5. `MEMORY.md` (main session only)

## Documentation Map

- [AGENTS.md](AGENTS.md): top-level operating rules and safety boundaries
- [docs/WORKSPACE_WORKFLOW.md](docs/WORKSPACE_WORKFLOW.md): first-run and every-session workflow
- [docs/FILE_REFERENCE.md](docs/FILE_REFERENCE.md): quick reference for root markdown files and ownership expectations
- [SOUL.md](SOUL.md): core behavior and boundaries
- [TOOLS.md](TOOLS.md): local environment notes and operational specifics
- [USER.md](USER.md): user profile and preferences (template)
- [IDENTITY.md](IDENTITY.md): assistant identity and avatar metadata (template)
- [HEARTBEAT.md](HEARTBEAT.md): periodic heartbeat checklist

## Notes

- `IDENTITY.md` and `USER.md` are intentionally template-driven and should be filled in by the human/assistant relationship over time.
- Keep durable memory in files, not in transient chat context.
