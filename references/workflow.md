# Workflow

Pacenote uses three modes: `read`, `execute`, and `fix`.

## `mode=read`

Use whenever explicit authorization to modify project files is absent, writes are forbidden, or the objective or scope needs clarification. Status, follow-up, handoff, inspection, and planning requests alone do not authorize changes.

Flow:

1. Check explicitly for `.pacenote/`.
2. If present, read `.pacenote/state.md`, then relevant entries in `.pacenote/journal.md` (state references and recent changes), then relevant entries in `.pacenote/decisions.md` (applicable decisions and known replacements, whether or not state references them).
3. Read other relevant working records following `SKILL.md`'s required read order. Inspect authoritative project sources and actual state only as needed.
4. If direct evidence conflicts with Pacenote, report state drift. Update files only if writes are authorized.
5. End with current objective, known facts, uncertainty, and the next bounded action.

Do not create or update `.pacenote/` in read mode. If the user explicitly approves creation or relevant changes, confirm the bounded objective and switch to execute or fix mode before writing.

## `mode=execute`

Use when the user explicitly authorizes a bounded implementation, cleanup, migration, documentation, or project-management objective. Normal continuation of authorized work also uses this mode; continuation alone does not grant new write authority.

Flow:

1. Confirm objective, endpoint, constraints, and write authorization.
2. If the Project Control Block exists, read `.pacenote/state.md`, then relevant entries in `.pacenote/journal.md` and `.pacenote/decisions.md` using the required read order in `SKILL.md`.
3. Read other relevant working records following `SKILL.md`'s required read order. Inspect actual project state and authoritative sources.
4. Make the smallest complete change group that satisfies the objective.
5. Run an implementation check.
6. Run or delegate outcome verification.
7. Append `journal.md`.
8. Update `state.md`.
9. Update `decisions.md` only for durable decisions.

Stop when the bounded objective is complete, verification fails and needs input, or the next action would expand scope.

Steps 7–9 maintain an existing `.pacenote/` as part of the authorized task; no separate maintenance approval is needed. They are routine recording, not a full alignment pass, and do not authorize creating a new `.pacenote/` or committing changes. Keep state current during the work when affected information changes; preserve other valid context. Record partial progress and failed verification before stopping when possible. If explicit edit restrictions prevent recording, report which records may be stale.

Consolidate affected state topics during routine updates. This does not require a full-history review or an alignment pass; leave unrelated valid context intact.

Within the authorized scope, maintain other affected working records according to their documented responsibilities.

## `mode=fix`

Use when the user explicitly authorizes a bounded repair of an evidenced failure, state drift, abnormal interruption, or a stale/contradictory Project Control Block. Discovering these problems without repair authorization remains read mode. This mode has the same authorization, verification, and recording requirements as execute mode; additionally, start from failure evidence, keep repairs scoped, and preserve unrelated passing areas.

Flow:

1. Read the newest failure, error, or drift evidence first, then `.pacenote/state.md` and relevant entries in `.pacenote/journal.md` and `.pacenote/decisions.md` using the required read order in `SKILL.md` when the Project Control Block exists.
2. Group visible failures by likely root cause.
3. Avoid broad rewrites of unrelated passing areas.
4. Apply the smallest durable fix.
5. Run an implementation check.
6. Run or delegate outcome verification.
7. Append `journal.md`, including failed checks and correction evidence.
8. Update `state.md`.
9. Update `decisions.md` only if a durable trap, workaround, or tradeoff was discovered.

Use the same current-state and partial-progress recording rules as execute mode.

## Deliverable preparation

When the authorized objective includes preparing a deliverable, review the applicable requirements and the complete delivery scope before packaging. Identify required files, dependencies, entry points, documentation, and outputs; report missing items.

Check that the generation or packaging process preserves the intended deliverable. Record its source and any manual changes or rebuild limitations in the relevant project records.

At handoff, identify the current deliverable and its location, the verification evidence that applies to it, and whether submission or delivery is confirmed. File creation or packaging alone does not establish submission.

## Requested document alignment

Use this procedure when the user asks to inspect, organize, or align project records. Keep the existing modes: inspect in `read`; make authorized document corrections in `execute` or `fix` as appropriate.

1. Read `.pacenote/state.md`, relevant entries in `.pacenote/journal.md` (referenced history and recent changes), and relevant entries in `.pacenote/decisions.md` (applicable decisions and known replacements, whether or not state references them). Prioritize uncertain items and prior failures rather than rescanning everything.
2. Separate internal document contradictions from claims requiring project or external evidence. Obtain evidence only through the user's permitted fact-checking method; otherwise report or delegate the unresolved checks.
3. Check that state covers the current objective, progress, constraints, evidence, blockers, and next action, and agrees with relevant records. Within the requested scope, check recorded locations and responsibilities.
4. Check historical IDs, references, corrections, and decision replacements within the alignment scope. Use `recovery.md` for repairs.
5. If edits are authorized, consolidate the current snapshot while preserving valid context and historical provenance; append a journal entry describing corrections and remaining uncertainty. For inspection-only requests, report proposed corrections in chat.
6. Read back the affected records and check their consistency. Report separately what was checked against project evidence and what remains pending.

Do not trigger this full procedure after every work group, on a fixed turn count, or merely because a new session starts. A discovered conflict affecting current state or the next action still needs immediate local correction or an uncertainty marker.

## Creating `.pacenote/`

Create only with explicit user approval. General implementation or repair authorization does not include creating a new `.pacenote/`. When the triggers below make durable state useful, briefly explain the benefit and suggest creation. Do not repeat a declined suggestion unless circumstances materially change.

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
