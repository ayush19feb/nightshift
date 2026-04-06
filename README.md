# Workspace Documentation

This repository is a personal agent workspace. It stores operating rules, identity/user context, and memory conventions so each new session can recover context safely.

## Quick Start

1. If this is first run, read [BOOTSTRAP.md](BOOTSTRAP.md).
2. Read [AGENTS.md](AGENTS.md) for session behavior and safety rules.
3. Read [SOUL.md](SOUL.md) and [USER.md](USER.md).
4. Check recent memory notes in `memory/YYYY-MM-DD.md` (today and yesterday).
5. In direct main sessions only, also read `MEMORY.md`.
6. For memory and heartbeat artifact boundaries, read [docs/MEMORY_HEARTBEAT_REFERENCE.md](docs/MEMORY_HEARTBEAT_REFERENCE.md).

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
- [docs/MEMORY_HEARTBEAT_REFERENCE.md](docs/MEMORY_HEARTBEAT_REFERENCE.md): lifecycle, cadence, and safety boundaries for memory and heartbeat state artifacts
- [SOUL.md](SOUL.md): core behavior and boundaries
- [TOOLS.md](TOOLS.md): local environment notes and operational specifics
- [USER.md](USER.md): user profile and preferences (template)
- [IDENTITY.md](IDENTITY.md): assistant identity and avatar metadata (template)
- [HEARTBEAT.md](HEARTBEAT.md): periodic heartbeat checklist

## Notes

- `BOOTSTRAP.md` is lifecycle-signaling: if present, onboarding is not complete yet; remove it only after first-run setup is done.
- `IDENTITY.md` and `USER.md` are intentionally template-driven and should be filled in by the human/assistant relationship over time.
- Keep durable memory in files, not in transient chat context.
