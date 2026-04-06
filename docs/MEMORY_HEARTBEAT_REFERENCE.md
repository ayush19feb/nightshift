# Memory and Heartbeat Artifact Reference

This document defines ownership, lifecycle, and safe-usage boundaries for workspace memory artifacts.

Related docs:

- [AGENTS.md](../AGENTS.md)
- [WORKSPACE_WORKFLOW.md](./WORKSPACE_WORKFLOW.md)
- [FILE_REFERENCE.md](./FILE_REFERENCE.md)

## Artifact Definitions

### `memory/YYYY-MM-DD.md`

Purpose:
- Raw daily chronology for decisions, outcomes, and notable context.

Ownership and update expectations:
- Maintained by the assistant during normal work.
- Append throughout the day as meaningful events happen.
- Keep entries concise and factual so later distillation is easy.

Usage cadence:
- Read today and yesterday at session start.
- Use as source material for long-term distillation into `MEMORY.md`.

Safe-usage boundaries:
- Do not treat as a policy file; it is operational history.
- Avoid storing sensitive secrets by default.
- Keep details useful for continuity, not exhaustive chat transcripts.

### `MEMORY.md`

Purpose:
- Curated long-term memory distilled from daily notes.

Ownership and update expectations:
- Shared human/assistant artifact.
- Update when durable preferences, decisions, or lessons emerge.
- Remove stale or superseded items during periodic maintenance.

Usage cadence:
- Read only in direct main sessions with the human.
- Refresh every few days (or during heartbeat maintenance) using recent daily notes.

Safe-usage boundaries:
- Never load in shared/group contexts.
- Do not mirror sensitive private data into contexts where it should not appear.
- Keep content stable and high-signal rather than event-by-event logs.

### `memory/heartbeat-state.json`

Purpose:
- Minimal machine-readable state for heartbeat polling recency (for example, last email/calendar/weather check times).

Ownership and update expectations:
- Assistant-maintained operational file.
- Update timestamps after heartbeat checks complete.
- Keep schema simple and stable over time.

Usage cadence:
- Read at heartbeat start when deciding whether checks are due.
- Write back only when check state changes.

Safe-usage boundaries:
- Store only lightweight state (timestamps/status flags).
- Do not store message bodies, credentials, tokens, or private conversation content.
- Treat as internal operational state, not a user-facing memory narrative.

Minimal example:

```json
{
  "lastChecks": {
    "email": 1703275200,
    "calendar": 1703260800,
    "weather": null
  }
}
```

## Lifecycle Notes

- The `memory/` directory can be created lazily when the first daily note or heartbeat state file is needed.
- Daily notes are high-frequency, append-oriented records.
- `MEMORY.md` is low-frequency, curated context.
- `memory/heartbeat-state.json` is operational metadata and should stay compact.
