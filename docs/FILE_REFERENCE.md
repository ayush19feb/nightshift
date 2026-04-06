# File Reference

Quick reference for the root markdown files in this workspace.

## Root Files

- `AGENTS.md`
Purpose: primary operating contract (session startup, safety, heartbeat behavior).
Ownership/edit expectations: living rules; update when workflow or safety policy changes.
Used when: at the start of every session and when deciding whether to act vs ask.

- `BOOTSTRAP.md`
Purpose: first-run onboarding instructions for a brand-new workspace.
Ownership/edit expectations: temporary file; remove after onboarding is complete.
Used when: only during initial setup.

- `SOUL.md`
Purpose: behavior principles, tone, and non-negotiable boundaries.
Ownership/edit expectations: shared human/assistant document; changes should be intentional.
Used when: every session before action.

- `USER.md`
Purpose: user profile template (name, preferences, timezone, evolving context).
Ownership/edit expectations: maintain as an evolving profile; do not auto-fill placeholders without user context.
Used when: every session to personalize responses.

- `IDENTITY.md`
Purpose: assistant identity template (name, vibe, emoji, avatar).
Ownership/edit expectations: maintain collaboratively; do not backfill placeholders automatically.
Used when: first run and periodic identity updates.

- `TOOLS.md`
Purpose: environment-specific operational notes (device names, hosts, local conventions).
Ownership/edit expectations: update when local tooling or environment details change.
Used when: tasks need local setup details not captured in shared skills.

- `HEARTBEAT.md`
Purpose: optional checklist for periodic proactive checks.
Ownership/edit expectations: keep short; empty file means no heartbeat tasking.
Used when: heartbeat prompt asks for proactive checks.

## Memory Files

For detailed lifecycle and safety boundaries, see [docs/MEMORY_HEARTBEAT_REFERENCE.md](./MEMORY_HEARTBEAT_REFERENCE.md).

- `memory/YYYY-MM-DD.md`
Purpose: raw daily chronology of decisions and events.
Ownership/edit expectations: append-only daily notes; keep factual and concise.
Used when: every session for recent context.

- `MEMORY.md`
Purpose: curated long-term memory distilled from daily notes.
Ownership/edit expectations: main-session-only context; trim obsolete items regularly.
Used when: direct main sessions, not shared/group contexts.

- `memory/heartbeat-state.json`
Purpose: machine-readable heartbeat check recency state (timestamps/status flags).
Ownership/edit expectations: assistant-maintained operational metadata; keep compact and schema-stable.
Used when: heartbeat polls decide whether checks are due and when to avoid duplicate checks.

## Additional Docs

- `README.md`: repository overview, quick start, and navigation.
- `docs/WORKSPACE_WORKFLOW.md`: first-run and recurring workflow.
- `docs/FILE_REFERENCE.md` (this file): concise ownership/use reference.
- `docs/MEMORY_HEARTBEAT_REFERENCE.md`: detailed lifecycle, cadence, and safety boundaries for memory and heartbeat artifacts.
