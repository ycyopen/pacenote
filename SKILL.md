---
name: pacenote
description: Durable project-state protocol for AI agent continuity and handoff. Use when a project has an existing `.pacenote/` directory, when the user asks to resume from durable state, when work is expected to span sessions or agents, when state drift/recovery matters, or when authorized implementation work needs semantic state, evidence, and decisions recorded. Do not use it to create or update files during pure discussion, naming, brainstorming, comparison, or when the user says not to modify files.
---

# Pacenote

Pacenote preserves semantic project execution state across agent sessions. Treat `.pacenote/` as the project's Project Control Block: the minimal durable state needed to inspect, resume, execute, verify, and recover work safely.

Default project-local layout:

```text
.pacenote/
├── state.md
├── journal.md
└── decisions.md
```

## Core controls

State the active mode before changing project files:

- `mode=read`: inspect `.pacenote/`, authoritative project sources, and actual project state. Do not write unless the user asked to align state files or approved the write.
- `mode=execute`: perform an authorized bounded objective, verify it, then update Pacenote.
- `mode=fix`: repair visible failure, drift, or interrupted work with scoped changes, then update Pacenote.
- `confirm=ask` by default: explain the next meaningful write before doing it.
- `confirm=proceed` only when the user gives a bounded objective that already authorizes the relevant work.

If the user explicitly says not to modify anything, do not create or update `.pacenote/`. Use `mode=read` and report proposed state corrections in chat.

## Trigger and write rules

Read existing `.pacenote/` automatically when present and relevant to the user's task.

Ask before creating `.pacenote/` when the project would benefit from durable handoff because work is expected to cross sessions, agents, milestones, costly recovery points, or verification boundaries.

Do not create or update `.pacenote/` when:

- the user is only discussing naming, planning, architecture, comparison, or feasibility;
- the user says "先不要改", "do not modify", or equivalent;
- the task is one-shot and fully resolved in chat;
- the project already has another suitable tracking system and the user has not approved adding Pacenote;
- writing would expand scope beyond the authorized task.

## Source-of-truth priority

For current state and requirements, prefer:

1. Direct current evidence from the repository, system, tests, user-provided output, or external verifier.
2. Authoritative project sources such as specs, issue trackers, docs, CI, tests, or maintainer instructions.
3. Current `.pacenote/state.md`.
4. Historical `.pacenote/journal.md` and `.pacenote/decisions.md`.
5. Chat memory or assumptions.

If Pacenote conflicts with direct evidence, treat it as state drift. Stop broad changes, rebuild current truth, and update Pacenote only if writes are authorized.

## Mode selection

| Situation | Mode |
|---|---|
| Existing `.pacenote/`, status question, handoff, resume, or "do not change" | `mode=read` |
| Authorized bounded implementation, cleanup, migration, or documentation work | `mode=execute` |
| Failing tests, error output, interrupted work, stale state, or state drift | `mode=fix` |
| Vague "continue", "auto", or "do whatever is needed" without endpoint | Ask for a bounded objective before writing |

## Required read order

When `.pacenote/` exists:

1. Read this `SKILL.md`.
2. Read `.pacenote/state.md`.
3. Read the tail of `.pacenote/journal.md`.
4. Read relevant entries in `.pacenote/decisions.md`.
5. Inspect actual project state needed for the request.
6. Determine `mode=read|execute|fix`.

Do not rely on default file search alone; explicitly check hidden `.pacenote/`.

## Update rules

After every logically complete `execute` or `fix` change group:

- Run an implementation check to confirm the intended change landed.
- Run or delegate outcome verification, and state what was not verified.
- Append `.pacenote/journal.md` with the action, evidence, checks, result, and state impact.
- Update `.pacenote/state.md` with current truth, evidence refs, blockers, and next action.
- Update `.pacenote/decisions.md` only for durable decisions that affect future work. If nothing decision-worthy changed, leave it unchanged and say so in the journal entry.

Do not treat `decisions.md` as a command log. Operational sequence and verification belong in `journal.md`.

## Handoff

On compaction, model switch, "接手", "跟上目前狀態", or similar:

1. Re-read this file.
2. Re-read `.pacenote/state.md`.
3. Read recent `.pacenote/journal.md`.
4. Read relevant `.pacenote/decisions.md`.
5. Compare with actual project state when the next action depends on it.
6. Continue from durable state and direct evidence, not chat memory alone.

## References

- `references/state-files.md`: file responsibilities, schemas, and entry formats.
- `references/workflow.md`: detailed read/execute/fix workflows.
- `references/recovery.md`: state drift, handoff, and recovery rules.
- `references/verification.md`: implementation checks and outcome verification.

## Templates

Use these only when creating a new `.pacenote/` with user authorization:

- `templates/state.template.md` -> `.pacenote/state.md`
- `templates/journal.template.md` -> `.pacenote/journal.md`
- `templates/decisions.template.md` -> `.pacenote/decisions.md`
