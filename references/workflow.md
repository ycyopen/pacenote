# Workflow

Follow the [shared mode and authorization rules](../SKILL.md#core-controls-and-mode-selection) and [operation boundaries](../SKILL.md#operations). The init, tidy, and align operations select a workflow; they do not replace the read, execute, and fix modes.

## `mode=read`

Use whenever explicit authorization to modify project files is absent, writes are forbidden, or the objective or scope needs clarification. Status, follow-up, handoff, inspection, and planning requests alone do not authorize changes.

Flow:

1. Check explicitly for `.pacenote/`.
2. If present, follow the [required read order](../SKILL.md#required-read-order). Inspect authoritative project sources and actual state only as needed.
3. Report any state drift without editing records.
4. End with the overall goal, current segment, known facts, uncertainty, and the next bounded action.

Do not create or update `.pacenote/` in read mode. If the user explicitly approves creation or relevant changes, state the bounded objective and switch to execute or fix mode before writing. Do not ask again for authorization already given.

## `mode=execute`

Use when the user explicitly authorizes a bounded implementation, cleanup, migration, documentation, or project-management objective. Normal continuation of authorized work also uses this mode; continuation alone does not grant new write authority.

Flow:

1. Confirm objective, endpoint, constraints, and write authorization.
2. If the Project Control Block exists, follow the [required read order](../SKILL.md#required-read-order). Inspect actual project state and authoritative sources needed for the objective.
3. Make the smallest complete change group that satisfies the objective.
4. Run an implementation check.
5. Run or delegate outcome verification.
6. Append `journal.md`.
7. Update affected current state in `state.md`.
8. Update `decisions.md` only for durable decisions.

Stop when the bounded objective is complete or verification fails and needs input. If the next action would exceed authorization, return to read mode and ask the user before proceeding.

These record updates maintain an existing `.pacenote/` as part of the authorized task; no separate maintenance approval is needed. They are routine recording, not a full alignment pass, and do not authorize creating a new `.pacenote/` or committing changes. Keep state current during the work when affected information changes; preserve other valid context. Record partial progress and failed verification before stopping when possible. If explicit edit restrictions prevent recording, report which records may be stale.

Consolidate affected state topics during routine updates. This does not require a full-history review or an alignment pass; leave unrelated valid context intact.

Within the authorized scope, maintain other affected working records according to their documented responsibilities.

## `mode=fix`

Use when the user explicitly authorizes a bounded repair of an evidenced failure, state drift, abnormal interruption, or a stale/contradictory Project Control Block. Discovering these problems without repair authorization remains read mode. This mode has the same authorization, verification, and recording requirements as execute mode; additionally, start from failure evidence, keep repairs scoped, and preserve unrelated passing areas.

Flow:

1. Read the newest failure, error, or drift evidence first, then follow the [required read order](../SKILL.md#required-read-order) when the Project Control Block exists.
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

## Tidying records

Use when the user asks to update and condense existing records, shorten an accumulated state snapshot, or prepare records before handoff. Ordinary handoff or routine maintenance alone does not start this operation. Use `read` for previews and `execute` or `fix` for authorized changes, following the shared mode-selection rules.

1. Follow the required read order in `SKILL.md`. Use known progress and available project evidence; inspect implicated facts or paths as needed without starting a comprehensive project or history audit.
2. Update affected objectives, progress, facts, verification status, blockers, next actions, and record locations or responsibilities. Keep unsupported claims uncertain and external verification pending.
3. Consolidate repeated state topics into their current status. Before removing resolved blockers, superseded next actions, or completed-event details that no longer affect current work, ensure their history is preserved in the journal or responsible project record. Retain valid constraints, uncertainty, completion status, and useful evidence references. When work was deferred for time, resources, or priority, preserve that reason and any pending verification so the summary does not imply the approach failed. Check the journal entries an item references; for an item without a reference, append a short journal entry preserving it before removing it. A full journal read is unnecessary.
4. Keep details in their responsible documents and necessary summaries in state. Journal changes are append-only: do not condense, rewrite, delete, or renumber existing entries. Preserve old decisions rather than deleting them to shorten the snapshot. Use `recovery.md` for evidenced historical corrections rather than silent edits.
5. For authorized changes, append a meaningful journal entry describing the tidy operation and its state impact. Update decisions only if a durable decision changed. If records are already current and concise, report that instead of manufacturing edits or an entry.
6. Read back affected records and check their consistency and referenced paths. Report what changed, which evidence was used, and what was not verified. For read-only requests, return proposed changes in chat instead.

Tidy does not itself authorize new experiments, runtime tests, broad fact-checking, or creating missing Pacenote files. Report broader discrepancies for alignment or resolve a local contradiction within existing authority; do not silently expand the operation. Record consistency checks do not establish that project behavior has been verified.

## Aligning records

Use when the user requests a review of record consistency, completeness, or agreement with the actual project. Updating or condensing records alone uses tidy instead. Establish the review scope from the request, using the current project's Pacenote and relevant working records unless the user specifies otherwise. Keep the existing modes: inspect in `read`; make authorized document corrections in `execute` or `fix` as appropriate.

1. Follow the required read order in `SKILL.md`. Review current-state claims and relevant records across the agreed scope, including supporting history, prior failures, and known decision replacements. Prioritize uncertain items without treating a recent tail or sampled claims as complete coverage; a full journal reread is not required when unrelated history does not affect the review.
2. Separate internal document contradictions from claims requiring project or external evidence. Obtain evidence only through the user's permitted fact-checking method; otherwise report or delegate the unresolved checks.
3. Check that state covers the overall goal, current segment, progress, constraints, evidence, blockers, and next action, and agrees with relevant records. Within the requested scope, check recorded locations and responsibilities.
4. Check historical IDs, references, corrections, and decision replacements within the alignment scope. Use `recovery.md` for repairs.
5. If edits are authorized, update and condense affected records using the tidy principles while preserving valid context and historical provenance; append a journal entry describing corrections and remaining uncertainty. Do not require a separate tidy operation. For inspection-only requests, report proposed corrections in chat.
6. Read back the affected records and check their consistency. Report separately what was checked against project evidence and what remains pending.

Do not trigger this full procedure after every work group, on a fixed turn count, or merely because a new session starts. A discovered conflict affecting current state or the next action still needs immediate local correction or an uncertainty marker. Record alignment does not authorize repairing project code or systems, launching costly experiments, or bypassing the user's verification restrictions.

## Creating `.pacenote/`

Create only with explicit user approval. A direct request to initialize `.pacenote/`, including invoking init for the target project, provides that approval unless the user requests a preview or forbids writes; do not ask again for approval already given. General implementation or repair authorization does not include creating a new `.pacenote/`. When the triggers below make durable state useful, briefly explain the benefit and suggest creation. Do not repeat a declined suggestion unless circumstances materially change.

Recommended creation triggers:

- work is expected to span more than one session;
- multiple agents may resume the project;
- the project has costly recovery or high state-drift risk;
- verified milestones or external checks need durable evidence;
- the user asks for durable project state or handoff.

Before creating records, inspect existing project files, authoritative requirements, and working-record conventions. Establish the overall goal, current segment, evidence, uncertainty, and next action; do not infer completed work from an artifact alone. Do not add Pacenote alongside another suitable tracking system without the user's approval.

When creating, copy and populate:

```text
templates/state.template.md      -> .pacenote/state.md
templates/journal.template.md    -> .pacenote/journal.md
templates/decisions.template.md  -> .pacenote/decisions.md
```

Template entries are examples, not established project facts. Replace placeholders with actual information. If no durable decision exists, omit the example decision entry and retain only the document title and purpose; do not create an empty or invented active `D0001`.

Do not overwrite existing live Pacenote files. If some files exist and others are missing, ask before filling the gaps unless the user already authorized repair.

Read back the created records, check their project paths and internal consistency, and report unresolved facts. Initialization does not verify the project's runtime behavior or authorize unrelated project changes.

## Handoff entry

Before ending a long `execute` or `fix` session, make sure `state.md` includes:

- overall goal and current segment status;
- verified facts;
- latest evidence refs;
- blockers;
- exact next action.

Append a journal entry if work changed state or if the handoff itself captures important recovery context.
