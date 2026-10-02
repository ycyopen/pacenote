# Workflow

Pacenote uses three modes: `read`, `execute`, and `fix`.

## `mode=read`

Use when the user asks for status, follow-up, handoff, inspection, planning without writes, or says not to modify files.

Flow:

1. Check explicitly for `.pacenote/`.
2. If present, read `state.md`, recent `journal.md`, and relevant `decisions.md`.
3. Inspect authoritative project sources and actual state only as needed.
4. If direct evidence conflicts with Pacenote, report state drift. Update files only if writes are authorized.
5. End with current objective, known facts, uncertainty, and the next bounded action.

Do not create `.pacenote/` in read mode unless the user explicitly asks for it.

## `mode=execute`

Use when the user authorizes a bounded implementation, cleanup, migration, documentation, or project-management objective.

Flow:

1. Confirm objective, endpoint, constraints, and write authorization.
2. Read the Project Control Block if it exists.
3. Inspect actual project state and relevant authoritative sources.
4. Make the smallest complete change group that satisfies the objective.
5. Run an implementation check.
6. Run or delegate outcome verification.
7. Append `journal.md`.
8. Update `state.md`.
9. Update `decisions.md` only for durable decisions.

Stop when the bounded objective is complete, verification fails and needs input, or the next action would expand scope.

## `mode=fix`

Use when there is visible failure evidence, state drift, interrupted work, or a stale/contradictory Project Control Block.

Flow:

1. Read the newest failure, error, or drift evidence first.
2. Group visible failures by likely root cause.
3. Avoid broad rewrites of unrelated passing areas.
4. Apply the smallest durable fix.
5. Run an implementation check.
6. Run or delegate outcome verification.
7. Append `journal.md`, including failed checks and correction evidence.
8. Update `state.md`.
9. Update `decisions.md` only if a durable trap, workaround, or tradeoff was discovered.

## Creating `.pacenote/`

Create only with user authorization.

Recommended creation triggers:

- work is expected to span more than one session;
- multiple agents may resume the project;
- the project has costly recovery or high state-drift risk;
- verified milestones or external checks need durable evidence;
- the user asks for durable project state or handoff.

When creating, copy:

```text
templates/state.template.md      -> .pacenote/state.md
templates/journal.template.md    -> .pacenote/journal.md
templates/decisions.template.md  -> .pacenote/decisions.md
```

Do not overwrite existing live Pacenote files. If some files exist and others are missing, ask before filling the gaps unless the user already authorized repair.

## Handoff entry

Before ending a long `execute` or `fix` session, make sure `state.md` includes:

- current objective status;
- verified facts;
- latest evidence refs;
- blockers;
- exact next action.

Append a journal entry if work changed state or if the handoff itself captures important recovery context.
