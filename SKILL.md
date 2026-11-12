---
name: pacenote
description: Durable project-state protocol for AI agent continuity and handoff. Use when a project has an existing `.pacenote/` directory, when the user asks to resume from durable state, when work is expected to span sessions or agents, when state drift/recovery matters, or when authorized implementation work needs semantic state, evidence, and decisions recorded. Read-only tasks do not authorize file changes. Maintain existing records as part of authorized implementation or repair; creating a new `.pacenote/` requires explicit user approval. Respect explicit restrictions on edits.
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

At the start of each task, explicitly state the mode, intended action, and scope boundaries. When the mode changes, state the new mode and what will happen next. Do not repeat the mode in every progress update or ask again for authorization already clearly given.

- `mode=read`: inspect `.pacenote/`, authoritative project sources, and actual project state without modifying project files. Without explicit write authorization, remain in this mode.
- `mode=execute`: perform an authorized bounded objective, verify it, then update Pacenote.
- `mode=fix`: repair an evidenced failure, state drift, or abnormal interruption within an explicitly authorized bounded objective, then update Pacenote. It has the same authorization, verification, and recording requirements as execute mode, with repair-focused constraints.
- `confirm=ask` by default: explain the next meaningful write before doing it.
- `confirm=proceed` only when the user gives a bounded objective that already authorizes the relevant work.

If the user explicitly says not to modify anything, do not create or update `.pacenote/`. Use `mode=read` and report proposed state corrections in chat.

## Trigger and write rules

Read existing `.pacenote/` automatically when present and relevant to the user's task.

When durable state would help the project, briefly explain why and suggest creating `.pacenote/`. Create it only with explicit user approval. Do not repeat the suggestion after the user declines unless circumstances materially change. See `references/workflow.md` for recommended creation triggers.

During authorized implementation or repair, maintaining an existing `.pacenote/` is part of the task. Update affected records whenever project state changes; separate maintenance approval is not required.

This does not authorize creating a new `.pacenote/`, unrelated historical cleanup, or committing changes. Respect explicit restrictions on edits and report any resulting stale records.

Do not create or update `.pacenote/` when:

- the task is read-only or relevant file changes are not authorized;
- the user says "先不要改", "do not modify", or equivalent;
- the task is one-shot and fully resolved in chat;
- the project already has another suitable tracking system and the user has not approved adding Pacenote;
- writing would expand scope beyond the authorized task.

## Record locations and responsibilities

Reuse existing working documents and conventions; do not require additional files or fixed locations.

In `state.md`, describe relevant working records: their locations, responsibilities, update conditions, and relationship to the core records.

Discuss new ongoing records before introducing them when neither existing conventions nor the user's request establish their placement and purpose. Document adopted arrangements; keep proposals distinct.

Within the authorized scope, update records whose information has changed. Keep detailed content in the responsible document and use necessary summaries and references elsewhere.

## Source-of-truth priority

For current state and requirements, prefer:

1. Direct current evidence from the repository, system, tests, user-provided output, or external verifier.
2. Authoritative project sources such as specs, issue trackers, docs, CI, tests, or maintainer instructions.
3. Current `.pacenote/state.md`.
4. Historical `.pacenote/journal.md` and `.pacenote/decisions.md`.
5. Chat memory or assumptions.

If Pacenote conflicts with direct evidence, treat it as state drift. Stop broad changes, rebuild current truth, and update Pacenote only if writes are authorized.

## Mode selection

1. Without explicit authorization to modify project files, or when writes are forbidden, use `mode=read`.
2. With explicit write authorization and a bounded objective:
   - Use `mode=fix` to repair an evidenced failure, state drift, or abnormal interruption.
   - Use `mode=execute` for other changes, including normal continuation.
3. If the objective or scope is unclear, remain in `mode=read` until clarified.

An existing `.pacenote/` determines what to read, not permission to write. Discovering a problem does not authorize repair. A request to implement or repair a specified change is explicit authorization within that scope; inspection, discussion, or an ambiguous request to continue is not.

## Required read order

When `.pacenote/` exists:

1. Read this `SKILL.md`.
2. Read `.pacenote/state.md`.
3. Read relevant entries in `.pacenote/journal.md`, including entries referenced by state and recent entries that may affect current work. A recent tail alone is not a complete handoff.
4. Read relevant entries in `.pacenote/decisions.md`, including applicable decisions and any known replacements, whether or not state references them.
5. Read other working records relevant to the request, using `state.md`'s recorded locations when available and existing project conventions. Check actual files when recorded paths are missing or outdated, and inspect actual project state as needed.
6. Confirm the mode using the selection rules above before making changes; announce any mode change.

Do not rely on default file search alone; explicitly check hidden `.pacenote/`.

## Update rules

After every logically complete `execute` or `fix` change group:

- Run an implementation check to confirm the intended change landed.
- Run or delegate outcome verification, and state what was not verified.
- Append `.pacenote/journal.md` with the action, evidence, checks, result, and state impact.
- Keep `.pacenote/state.md` current whenever work changes the objective, progress, known facts, verification status, blockers, or next action. Update affected topics in place, consolidating each into its current status rather than accumulating checkpoint summaries. Preserve other still-valid handoff context; do not replace the whole snapshot with the latest action summary.
- Record durable decisions when they are made or changed, including which earlier decision or part they replace. If nothing decision-worthy changed, leave `decisions.md` unchanged and say so in the journal entry.

Record meaningful checkpoints and partial failures before pausing when possible, including completed work, remaining work, and pending verification. Do not wait for success to document changed state; individual commands do not each need an entry.

Do not treat `decisions.md` as a command log. Operational sequence and verification belong in `journal.md`.

## On-demand alignment

Routine updates keep state current; they do not require a full history scan or cross-file audit. When the user requests document alignment or cleanup, use `references/workflow.md` to check consistency and completeness, and `references/recovery.md` for historical corrections. Do not schedule automatic alignment or recurring reminders.

Resolve a discovered contradiction that affects current state or the next action locally, or mark it uncertain, without waiting for an alignment pass. Inspection alone does not authorize document edits. Follow the user's chosen fact-checking method; document consistency is not proof that project claims are true.

## Handoff

On compaction, model switch, "接手", "跟上目前狀態", or similar:

1. Re-read this file.
2. Re-read `.pacenote/state.md`.
3. Read relevant entries in `.pacenote/journal.md`, including entries referenced by state and recent entries that may affect current work.
4. Read relevant entries in `.pacenote/decisions.md`, including applicable decisions and any known replacements, whether or not state references them.
5. Read other working records relevant to the next action using the required read order above. Compare with actual project state as needed.
6. Continue from durable state and direct evidence, not chat memory alone.

Handoff does not automatically require a full alignment pass.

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
