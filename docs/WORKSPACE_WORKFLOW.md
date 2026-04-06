# Workspace Workflow

This guide defines the minimal operating workflow for this workspace.

For memory and heartbeat artifact boundaries, see [MEMORY_HEARTBEAT_REFERENCE.md](./MEMORY_HEARTBEAT_REFERENCE.md).

## First Run (Bootstrap)

Use this flow when the workspace is brand new:

1. Read [BOOTSTRAP.md](../BOOTSTRAP.md).
2. Establish identity and user context.
3. Fill templates in [IDENTITY.md](../IDENTITY.md) and [USER.md](../USER.md).
4. Review [SOUL.md](../SOUL.md) and align behavior/boundaries.
5. Delete `BOOTSTRAP.md` only when onboarding is complete.

## Every Session

Start each session with this order:

1. Read [AGENTS.md](../AGENTS.md) for operating and safety rules.
2. Read [SOUL.md](../SOUL.md).
3. Read [USER.md](../USER.md).
4. Read `memory/YYYY-MM-DD.md` for today and yesterday.
5. If in a direct main session with the human, also read `MEMORY.md`.

## Memory Lifecycle

Use three memory/operational context layers:

- Daily notes: `memory/YYYY-MM-DD.md`
- Curated long-term memory: `MEMORY.md`
- Heartbeat operational state: `memory/heartbeat-state.json`

Lifecycle pattern:

1. Capture decisions, outcomes, and context in daily notes as they happen.
2. For heartbeat polls, read `memory/heartbeat-state.json` before checks and update it after check state changes.
3. Periodically distill durable lessons into `MEMORY.md`.
4. Keep `MEMORY.md` concise by removing stale or superseded items.
5. Do not load `MEMORY.md` in shared contexts; main session only.

## Safety Boundaries

Default behavior:

- Safe internal actions (read files, organize docs, inspect status) can proceed without approval.
- External actions (email, posting, outbound messaging, anything leaving the machine) require explicit approval.
- Avoid destructive commands unless explicitly approved.

## Operating Principle

Write important context to files immediately. Session memory is transient; workspace files are persistent.
