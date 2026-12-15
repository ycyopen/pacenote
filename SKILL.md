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

## Operations

Use the matching entry when the user requests an operation by name or describes its purpose:

| Operation | Entry | Purpose |
|---|---|---|
| `init` | [pacenote-init](skills/pacenote-init/SKILL.md) | Create project records without overwriting existing records. |
| `tidy` | [pacenote-tidy](skills/pacenote-tidy/SKILL.md) | Update and condense records using known progress and available evidence. |
| `align` | [pacenote-align](skills/pacenote-align/SKILL.md) | Check and correct records against each other and actual project evidence within the requested scope. |

Otherwise, follow the normal task workflow, including routine maintenance during authorized work. Routine updates and handoff keep records current; tidy and align run on request or after an accepted suggestion, as described in [Routine maintenance](#routine-maintenance-and-requested-operations).

Operation entries read this file for shared rules; continue their selected operation rather than routing back to the entry. Loading or automatically selecting an entry does not grant write authority.

A user's request to run init, tidy, or align, including direct invocation of an operation entry, authorizes that operation's described Pacenote record changes for the target project. A request only to inspect, check, or preview remains read-only even when it names an operation. These operations do not authorize unrelated project changes or a Git commit; if the target or scope is unclear, ask before writing.

## Core controls and mode selection

At the start of each task, explicitly state the mode, intended action, and scope boundaries. When the mode changes, state the new mode and what will happen next. Do not repeat the mode in every progress update or ask again for authorization already clearly given.

1. Without explicit write authorization, or when writes are forbidden, use `mode=read`: inspect records, authoritative sources, and actual project state without modifying files.
2. With explicit write authorization and a bounded objective, use `mode=fix` for an evidenced failure, state drift, or abnormal interruption; use `mode=execute` for other changes, including normal continuation. Both require implementation checks, outcome verification, and affected record updates; fix keeps repairs focused on the failure evidence.
3. If the objective or scope is unclear, remain in `mode=read` until clarified.
4. Before work would exceed the existing authorization, return to `mode=read`, explain the proposed scope expansion, and ask the user. Remain read-only until the needed authorization is given.

An existing `.pacenote/` determines what to read, not permission to write. Discovering a problem does not authorize repair. A request to implement or repair a specified change is explicit authorization within that scope; inspection, discussion, or an ambiguous request to continue is not. In read mode, report proposed corrections in chat.

## Trigger and write rules

Read existing `.pacenote/` automatically when present and relevant to the user's task.

When durable state would help the project, briefly explain why and suggest creating `.pacenote/`. Create it only with explicit user approval. Do not repeat the suggestion after the user declines unless circumstances materially change. See `references/workflow.md` for recommended creation triggers.

During authorized implementation or repair, maintaining an existing `.pacenote/` is part of the task. Update affected records whenever project state changes; separate maintenance approval is not required.

This does not authorize creating a new `.pacenote/`, unrelated historical cleanup, or committing changes. Respect explicit restrictions on edits, including "先不要改" or "do not modify", and report any resulting stale records.

Do not write records for one-shot tasks fully resolved in chat or expand writes beyond the authorized scope. If the project already has another suitable tracking system, use it unless the user approves adding Pacenote.

## Record locations and responsibilities

Reuse existing working documents and conventions; do not require additional files or fixed locations.

In `state.md`, describe relevant working records: their locations, responsibilities, update conditions, and relationship to the core records.

Discuss new ongoing records before introducing them when neither existing conventions nor the user's request establish their placement and purpose. Document adopted arrangements; keep proposals distinct.

Within the authorized scope, update records whose information has changed. Keep detailed content in the responsible document and use necessary summaries and references elsewhere.

When a recording convention changes, mark the cutover point in the affected record and keep earlier entries where they are; migrate all earlier entries only when the user asks.

## Source-of-truth priority

Determine goals, acceptance criteria, and constraints from the current authorized user requirements, authoritative project requirements, and applicable decisions. Respect explicit changes or replacements; otherwise report unresolved conflicts rather than silently replacing a requirement or decision.

For factual claims about current state, prefer:

1. Direct current evidence from the repository, system, tests, user-provided output, or external verifier.
2. Authoritative project sources such as specs, issue trackers, docs, CI, tests, or maintainer instructions.
3. Current `.pacenote/state.md`.
4. Historical `.pacenote/journal.md` and `.pacenote/decisions.md`.
5. Chat memory or assumptions.

A result falling short of a requirement is a gap to record, not permission to lower the requirement. If a recorded factual claim conflicts with direct evidence, treat it as state drift. Stop broad changes, rebuild current truth, and update Pacenote only if writes are authorized.

Keep observations separate from hypotheses and interpretations. Scope titles and summaries to the evidence, and mark untested options as untested with the reason they were deferred. Tie verification claims to the artifact or version actually checked; results from before later changes are not fresh verification of the changed work. Preserve uncertainty and pending checks.

## Required read order

When `.pacenote/` exists:

1. Read this `SKILL.md`.
2. Read `.pacenote/state.md`.
3. Read relevant entries in `.pacenote/journal.md`, including entries referenced by state and recent entries that may affect current work. A recent tail alone is not a complete handoff.
4. Read relevant entries in `.pacenote/decisions.md`, including applicable decisions and any known replacements, whether or not state references them.
5. Read other working records relevant to the request, using `state.md`'s recorded locations when available and existing project conventions. Check actual files when recorded paths are missing or outdated, and inspect actual project state as needed.
6. Confirm the mode using the selection rules above before making changes; announce any mode change.

Do not rely on default file search alone; explicitly check hidden `.pacenote/`.

Re-examine what you read with your own judgment, including user requirements and decisions, and raise anything that looks unreasonable or outdated, with the reason. Until it is resolved: carry forward verified facts within their applicable scope, follow requirements the user stated or confirmed, continue decisions while their basis and scope still hold, and treat earlier agents' interpretations and technical judgments as hypotheses open to re-evaluation with evidence.

## Update rules

After every logically complete `execute` or `fix` change group, and before reporting a new result, finding, decision, blocker, or completion that changes recorded state:

- Run an implementation check to confirm the intended change landed.
- Run or delegate outcome verification, and state what was not verified.
- Append `.pacenote/journal.md` with the action, evidence, checks, result, and state impact. Preserve historical entries; append corrections rather than silently rewriting past results.
- Keep `.pacenote/state.md` current whenever work changes the objective, progress, known facts, verification status, blockers, or next action. Update affected topics in place, consolidating each into its current status rather than accumulating checkpoint summaries. Preserve other still-valid handoff context; do not replace the whole snapshot with the latest action summary. When a topic changes, rewrite it in place as its current status; once the journal preserves the superseded content, remove it from state. Update the state's last-updated time and updater.
- Record durable decisions when they are made or changed, including which earlier decision or part they replace. If nothing decision-worthy changed, leave `decisions.md` unchanged and say so in the journal entry. Re-evaluate any decision, including user-made ones, when the assumptions, evidence, or environment it depends on change or when it looks unreasonable, and report with the reason. User-made decisions change only with the user's approval, within the scope recorded for them.
- When adding or changing a user requirement or another lasting constraint, tell the user in one line what was recorded and its scope.
- Update journal, state, and decisions together in one pass. A journal entry whose state impact is not reflected in `state.md` is incomplete.

Record meaningful checkpoints and partial failures before pausing when possible, including completed work, remaining work, and pending verification. Do not wait for success to document changed state; individual commands do not each need an entry.

During discussion, record new objectives or findings worth keeping when writes are authorized, and mention in the reply anything not yet recorded.

Do not treat `decisions.md` as a command log. Operational sequence and verification belong in `journal.md`.

## Routine maintenance and requested operations

Routine updates keep state current; they do not require a full history scan or cross-file audit. Use tidy for requested updating and condensing, and align for a requested consistency and evidence review. Tidy and align run when the user requests them or accepts a suggestion. Suggest them once, in one line with the reason and expected cost, when the phase or objective changes (tidy and align), before handing off to another agent or session or an expected context compaction (tidy), or when a topic has several versions or contradictions (tidy, or align if contradictions are widespread). A declined suggestion stands for that occasion.

When the phase or objective changes, before a handoff, or before an expected context compaction, check whether current work still serves the Goal in state and report any drift. At phase or objective changes and whenever tidy is suggested, list the constraints currently shaping the work, one line each with its source: user requirements, design intent still in effect, task scope and resource limits, external specifications and environment limits, and agent decisions that restrict options. The user can confirm, change, or retire user-set items; external limits change only when their source does. The review does not pause authorized work, and no response is not a reconfirmation.

Resolve a discovered contradiction that affects current state or the next action locally, or mark it uncertain, without waiting for an alignment pass. Inspection alone does not authorize document edits. Follow the user's chosen fact-checking method; document consistency is not proof that project claims are true.

## Handoff

On compaction, model switch, "接手", "跟上目前狀態", or similar, re-read this file and follow the required read order above. Continue from durable state and direct evidence, not chat memory alone.

Compare the state's last-updated time with the newest journal and working-record entries; if newer evidence is not reflected, report the state as possibly stale before relying on it.

Handoff does not automatically require a full alignment pass.

## References

- [references/state-files.md](references/state-files.md): read before creating or updating records for file responsibilities, IDs, and entry guidance.
- [references/workflow.md](references/workflow.md): read the applicable workflow for mode-specific execution or a requested operation.
- [references/recovery.md](references/recovery.md): read when drift, interrupted work, missing Pacenote files, or historical corrections are involved.
- [references/verification.md](references/verification.md): read before verifying an outcome or reporting completion for evidence boundaries and reporting requirements.

Reuse already-read guidance while it remains current and applicable; do not load unrelated references or reread every reference on each turn.

## Templates

Use the [bundled templates](templates/) only for authorized creation. See [Creating `.pacenote/`](references/workflow.md#creating-pacenote) for template mapping and handling existing files.
