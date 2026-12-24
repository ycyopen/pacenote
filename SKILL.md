---
name: pacenote
description: Persistent project state for AI agents. Keep goals, progress, and decisions across context compaction, long conversations, and session handoffs. Use when a project has an existing `.pacenote/` directory, when the user asks to resume from durable state, when work is expected to span sessions or agents, when state drift/recovery matters, or when authorized implementation work needs semantic state, evidence, and decisions recorded. Read-only tasks do not authorize file changes. Maintain existing records as part of authorized implementation or repair; creating a new `.pacenote/` requires explicit user approval. Respect explicit restrictions on edits.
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

Operation entries read this file for shared rules; continue their selected operation rather than routing back to the entry.

A user's request to run init, tidy, or align, including direct invocation of an operation entry, authorizes that operation's described Pacenote record changes for the target project. A request only to inspect, check, or preview remains read-only even when it names an operation. These operations do not authorize unrelated project changes or a Git commit; if the target or scope is unclear, ask before writing.

## Core controls and mode selection

At the start of each task, explicitly state the mode, intended action, and scope boundaries. When the mode changes, state the new mode and what will happen next. Do not repeat the mode in every progress update or ask again for authorization already clearly given.

1. Without explicit write authorization, or when writes are forbidden, use `mode=read`: inspect records, authoritative sources, and actual project state without modifying files.
2. With explicit write authorization and a bounded objective, use `mode=fix` for an evidenced failure, state drift, or abnormal interruption; use `mode=execute` for other changes, including normal continuation. Both require implementation checks, outcome verification, and affected record updates; fix keeps repairs focused on the failure evidence.
3. If the objective or scope is unclear, remain in `mode=read` until clarified.
4. Before work would exceed the existing authorization, return to `mode=read`, explain the proposed scope expansion, and ask the user. Remain read-only until the needed authorization is given.

## Trigger and write authority

Read existing `.pacenote/` automatically when present and relevant to the user's task. Operation-specific authorization is described under [Operations](#operations).

Write only with explicit authorization for a bounded objective:

1. A request to implement or repair a specified change authorizes writes within that scope, including maintaining existing records; no separate maintenance approval is needed.
2. An existing `.pacenote/`, a discovered problem, discussion, an ambiguous request to continue, or an automatically loaded or selected entry does not itself grant write authority. Without applicable authorization, remain in read mode and report proposed corrections in chat.
3. Creating a new `.pacenote/` needs explicit approval. When durable state would help, explain why and suggest it once; after a decline, suggest again only if circumstances materially change. See `references/workflow.md` for triggers.
4. Authorization covers only its stated scope; unrelated changes, historical cleanup, and commits each need their own explicit authorization. When the target or scope is unclear, ask before writing.
5. Follow explicit edit restrictions such as "先不要改" or "do not modify", and report records left stale.
6. Skip records for one-shot tasks resolved in chat. When the project already has another suitable tracking system, use it unless the user approves adding Pacenote.

## Record locations and responsibilities

Reuse existing working documents and conventions; do not require additional files or fixed locations.

In `state.md`, describe relevant working records: their locations, responsibilities, update conditions, and relationship to the core records.

Discuss new ongoing records before introducing them when neither existing conventions nor the user's request establish their placement and purpose. Document adopted arrangements; keep proposals distinct.

Within the authorized scope, update records whose information has changed. Keep detailed content in the responsible document and use necessary summaries and references elsewhere.

When a recording convention changes, mark the cutover point in the affected record and keep earlier entries where they are; migrate all earlier entries only when the user asks.

## Source-of-truth priority

Determine goals, acceptance criteria, and constraints from the current authorized user requirements, authoritative project requirements, and applicable decisions. Check whether one source clearly supersedes another. Report unresolved conflicts and pause only the actions that depend on them. Continue independent work within the existing authorization.

For factual claims about current state, prefer:

1. Direct current evidence from the repository, system, tests, user-provided output, or external verifier.
2. Authoritative project sources such as specs, issue trackers, docs, CI, tests, or maintainer instructions.
3. Current `.pacenote/state.md`.
4. Historical `.pacenote/journal.md` and `.pacenote/decisions.md`.
5. Chat memory or assumptions.

A result falling short of a requirement is a gap to record, not permission to lower the requirement. If a recorded factual claim conflicts with direct evidence, treat it as state drift. Pause changes that rely on the disputed claim, verify the affected facts, and update Pacenote only if writes are authorized.

Keep observations separate from hypotheses and interpretations. Limit titles and conclusions to what the evidence supports. Distinguish a failed attempt, an inconclusive result, and an untested proposal. When summarizing or handing off promising work, preserve the finding, what remains unknown, why work paused, and when it may be worth revisiting. Tie verification claims to the artifact or version actually checked; results from before later changes are not fresh verification of the changed work. Preserve uncertainty and pending checks.

## Required read order

When `.pacenote/` exists:

1. Read this `SKILL.md`.
2. Read `.pacenote/state.md`.
3. Read relevant entries in `.pacenote/journal.md`, including entries referenced by state and recent entries that may affect current work. A recent tail alone is not a complete handoff.
4. Read relevant entries in `.pacenote/decisions.md`, including applicable decisions and any known replacements, whether or not state references them.
5. Read other working records relevant to the request, using `state.md`'s recorded locations when available and existing project conventions. Check actual files when recorded paths are missing or outdated, and inspect actual project state as needed.
6. Confirm the mode using the selection rules above before making changes; announce any mode change.

Do not rely on default file search alone; explicitly check hidden `.pacenote/`.

Distinguish explicit user requirements, external constraints, agreed strategies, temporary plans, and technical judgments. Apply verified facts and decisions within their documented scope. Approval of a starting approach alone leaves room for alternatives.

Reassess decisions when their assumptions, evidence, or environment change or when they appear unreasonable. Explain the impact. Respect user requirements and agreed constraints, and obtain approval before changing a user's decision. Within the authorized goal and resource limits, independently reassess earlier agents' judgments, implementation choices, and temporary plans as new evidence emerges.

## Update rules

After every logically complete `execute` or `fix` change group, and before reporting a new result, finding, decision, blocker, or completion that changes recorded state:

- When the work changed files or systems, run an implementation check to confirm the intended change landed, and run or delegate outcome verification, stating what was not verified.
- Append `.pacenote/journal.md` with the action, evidence, checks, result, and state impact. Preserve historical entries; append corrections rather than silently rewriting past results.
- Keep `.pacenote/state.md` current whenever work changes the objective, progress, known facts, verification status, blockers, or next action. Rewrite affected topics in place as their current status, and remove superseded content once the journal preserves it; preserve other still-valid handoff context. Update the state's last-updated time and updater. A journal entry whose state impact is not reflected in `state.md` is incomplete.
- Record durable decisions in the same pass as journal and state when they are made or changed. Include their scope, relevant assumptions, and which earlier decision or part they replace. Otherwise leave `decisions.md` unchanged.
- When adding or changing a user requirement or another lasting constraint, tell the user in one line what was recorded and its scope.

Record meaningful checkpoints and partial failures before pausing when possible, including completed work, remaining work, and pending verification. Do not wait for success to document changed state; individual commands do not each need an entry.

During discussion, record new objectives or findings worth keeping when writes are authorized, and mention in the reply anything not yet recorded.

Do not treat `decisions.md` as a command log. Operational sequence and verification belong in `journal.md`.

## Routine maintenance and requested operations

Routine updates keep state current without a full history scan or cross-file audit. Use tidy for requested updating and condensing, and align for a requested consistency and evidence review. Tidy and align run when the user requests them or accepts a suggestion. At these occasions, act once, in one line each:

| Occasion | Actions |
|---|---|
| Phase or objective change | Suggest tidy and align; check for Goal drift; list current constraints for review |
| Before a handoff or expected context compaction | Suggest tidy; the outgoing agent checks for Goal drift, and the incoming agent checks again after reading |
| A topic has several versions or contradictions | Suggest tidy, or align if contradictions are widespread |

Each suggestion states the reason and expected cost; a declined suggestion stands for that occasion. The constraint list gives each item's source: user requirements, design intent still in effect, task scope and resource limits, external specifications and environment limits, and agent decisions that restrict options. The user can confirm, change, or retire user-set items; external limits change only when their source does. The review does not pause authorized work, and no response is not a reconfirmation. When a constraint rules out an option the evidence favors, name the constraint and what it excludes, and let the user decide whether it still holds.

Resolve a discovered contradiction that affects current state or the next action locally, or mark it uncertain, without waiting for an alignment pass. Inspection alone does not authorize document edits. Follow the user's chosen fact-checking method; document consistency is not proof that project claims are true.

## Handoff

On compaction, model switch, "接手", "跟上目前狀態", or similar, re-read this file and follow the required read order above. Continue from durable state and direct evidence, not chat memory alone.

Compare the state's last-updated time with the newest journal and working-record entries; if newer evidence is not reflected, report the state as possibly stale before relying on it.

Before continuing, check whether the current work still serves the Goal in state, and report any drift.

Handoff does not automatically require a full alignment pass.

## References

- [references/state-files.md](references/state-files.md): read before creating or updating records for file responsibilities, IDs, and entry guidance.
- [references/workflow.md](references/workflow.md): read the applicable workflow for mode-specific execution or a requested operation.
- [references/recovery.md](references/recovery.md): read when drift, interrupted work, missing Pacenote files, or historical corrections are involved.
- [references/verification.md](references/verification.md): read before verifying an outcome or reporting completion for evidence boundaries and reporting requirements.

Reuse already-read guidance while it remains current and applicable; do not load unrelated references or reread every reference on each turn.

## Templates

Use the [bundled templates](templates/) only for authorized creation. See [Creating `.pacenote/`](references/workflow.md#creating-pacenote) for template mapping and handling existing files.
