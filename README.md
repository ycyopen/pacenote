# Pacenote

[繁體中文](README.zh-TW.md)

Pacenote maintains project history and current state through structured Markdown records, supporting agent handoff, continuity across sessions, and recovery.

It is available as an agent skill.

## Purpose

Use the records to check where the project stands and what to do next. Consult the history for previous attempts, evidence, and decision rationale when continuing work or handing it to another agent.

Pacenote suits projects that span sessions or involve multiple agents. Its rules address common mistakes:

- continuing from an outdated chat summary;
- repeating failed attempts because their results were not preserved;
- treating an assumption written in a state file as a verified fact;
- replacing the whole project snapshot with the latest action summary;
- losing the reason for a decision when another agent takes over;
- reporting completion when verification is still pending.

You can use it without Git, including for projects outside software development. Short tasks resolved in chat usually do not need state files.

## Workflow and features

### Project-state files

Pacenote uses three Markdown files inside the project:

```text
.pacenote/
├── state.md
├── journal.md
└── decisions.md
```

- `state.md`: overall goal with design intent and user requirements, current segment, progress, known facts, uncertainty, verification status, next action, and when and by whom it was last updated.
- `journal.md`: work checkpoints, evidence, results, failed attempts, and partial progress.
- `decisions.md`: choices that affect later work, who made them, their rationale and trade-offs, and replacements of earlier decisions.

These files form the project's **Project Control Block**, a term borrowed from operating systems. An agent saves enough state for another session to resume work, summarizing actions and results rather than copying the entire chat or command output.

Keep additional working records wherever the project already maintains them. State describes their locations, responsibilities, and update conditions. Agents use this description alongside existing project conventions to find and maintain relevant records. Discuss new arrangements before adopting them when neither conventions nor the user's request establish them.

### Default workflow

1. Read the current state, relevant journal entries, and applicable decisions. Reassess anything whose basis has changed or that looks unreasonable, and explain the impact.
2. Check the actual project evidence needed for the request.
3. State the mode, intended action, and scope before working.
4. Perform authorized work toward a bounded objective.
5. Confirm that changes landed and verify the outcome, or report pending or delegated verification.
6. Update journal, state, and decisions together, including before reporting new results, and preserve decisions when they matter.

Keep state current during the work, including after failed or interrupted attempts. Request tidy when records need updating and condensing, or align when you need a review of consistency, completeness, and agreement with actual project evidence. Neither is required after each turn or handoff. The agent suggests tidy and align at phase or objective changes, and tidy before a handoff or expected context compaction; it checks for goal drift on both occasions. When a topic shows several versions or contradictions, it suggests tidy, or align if contradictions are widespread. At phase or objective changes it also lists the constraints shaping the work for review, and it raises any constraint that rules out an option the evidence favors.

When taking over, the agent compares the state's last-updated time with newer records. If newer evidence is not reflected, it reports the state as possibly stale before relying on it.

### Operations

Pacenote is one package with a main entry and three operation entries. They share the same protocol, workflows, and templates.

| Entry | Purpose |
|---|---|
| `pacenote` | Inspect or resume work and maintain existing records during authorized tasks. |
| [`pacenote-init`](skills/pacenote-init/SKILL.md) | Create project records without overwriting existing records. |
| [`pacenote-tidy`](skills/pacenote-tidy/SKILL.md) | Update and condense records using known progress and available evidence, without a comprehensive audit. |
| [`pacenote-align`](skills/pacenote-align/SKILL.md) | Check and correct records against each other and actual project evidence within the requested scope. |

Routine maintenance does not need a separate update operation. Tidy can prepare records before handoff; ordinary handoff remains part of the main entry. Align includes necessary updating and condensing, so a separate tidy is not required afterward.

Tidy primarily consolidates the current state snapshot. It may append missing history or a meaningful tidy checkpoint to the journal, but does not condense, rewrite, delete, or renumber existing journal entries. If no changes are needed, it does not manufacture an entry.

Operations describe the requested work; `read`, `execute`, and `fix` describe how it may proceed. A direct request to run an operation, including invoking its entry, authorizes its described record changes for the target project. Loading an entry automatically does not grant that authority, and a preview or inspection-only request stays read-only even when it names an operation. None of these operations authorizes unrelated project changes or a Git commit.

### Usage modes and authorization

| Mode | Purpose |
|---|---|
| `mode=read` | Inspect and report without modifying project files. |
| `mode=execute` | Implement an explicitly authorized, bounded objective. |
| `mode=fix` | Repair an evidenced failure, state drift, or interrupted work within an explicitly authorized scope. |

Finding a problem does not authorize fixing it. During authorized implementation or repair, the agent maintains existing Pacenote records unless the user restricts those edits. Creating a new `.pacenote/` requires explicit approval.

Before work exceeds existing authorization, the agent returns to read mode and asks the user. Authorized work proceeds without repeated approval requests.

### Verification and recovery

The agent checks both whether the intended change landed and whether it achieved the required result. If the user or an external verifier must perform a check, the agent records it as pending until evidence returns.

Records do not override direct evidence or authoritative project requirements. If they disagree with the actual project state, the agent investigates the discrepancy and corrects records only within its write authorization.

Requirements and applicable decisions define what should be achieved; current evidence establishes what actually happened. Record a gap between them without lowering the requirement to match the result.

The agent records the scope and assumptions behind decisions. A temporary plan applies within its stated limits. Agents can reassess technical choices as evidence changes, and must obtain approval before changing a user's decision.

Summaries and handoffs distinguish failed attempts, inconclusive results, and untested ideas. They preserve promising findings, open questions, reasons for deferral, and conditions for revisiting them.

When authoritative sources conflict, the agent checks whether one supersedes the other. An unresolved conflict pauses only the affected actions. Independent work can continue within the existing authorization.

### Git references

Git tracks file versions; Pacenote tracks semantic project state. Pacenote maintenance does not depend on committing changes, and using the skill does not authorize a Git commit.

When committing, record the Git commit SHA in the journal. Include a reference Git commit in state when it helps handoff or identifies the version tested. Record test results separately from Git commit results.

Using Pacenote does not require putting `.pacenote/` in Git.

## Installation

Place this repository in the skill directory configured for your agent client, using `pacenote` as the skill folder name. Keep `SKILL.md`, `skills/`, `references/`, `templates/`, and `agents/` together; the operation entries reference the shared files rather than carrying copies.

Nested entry discovery depends on the client. Check that the three operation names appear before relying on direct invocation. The main entry also routes to them when you request init, tidy, or align; exposing each operation in a client's selector may require additional discovery configuration.

The skill directory contains reusable instructions. Each project's `.pacenote/` contains its own records.

For a client without native skill loading, ask it to read this repository's [`SKILL.md`](SKILL.md) before using the protocol.

### Update

For a manual Git clone, update the installed skill with:

```bash
git -C <pacenote-skill-directory> pull --ff-only
```

Review local skill edits before updating. Updating the skill does not automatically rewrite existing project records.

## Usage

### Select an operation

In Codex, when the operation entries are discovered, select or mention them directly:

```text
$pacenote-init
$pacenote-tidy
$pacenote-align
```

Other clients may use a different invocation prefix. You can also ask the main Pacenote skill to perform the operation by name or purpose. Keep the target project and any edit or verification restrictions in the request.

### Create records for a new project

```text
Use Pacenote to create .pacenote/ for this project.
Read the existing project files first and mark anything uncertain.
```

The agent uses the bundled templates without overwriting existing records.

### Resume without making changes

```text
Read this project's Pacenote records and inspect the current status.
Tell me the blockers and next action. Do not modify anything.
```

The agent uses `mode=read` and reports discrepancies in chat rather than correcting files.

### Implement or repair scoped work

```text
Add CSV export to the existing report page and test it.
Maintain the existing Pacenote records. Do not commit or push.
```

```text
Fix the failure shown in this test output.
Keep the repair scoped and record the result in the existing Pacenote files.
```

The agent uses `mode=execute` or `mode=fix`, verifies the relevant changes, and maintains existing records within the task's authorization.

### Request document alignment

```text
Check whether the Pacenote records agree with the current project.
Update inconsistent or incomplete records, and report claims that still need verification.
```

Alignment reviews the records; it does not itself prove that every project claim is correct.

### Update and condense records

```text
Tidy this project's Pacenote records using the known progress.
Consolidate state, preserve history and pending verification, and do not run a full alignment audit.
```

Tidy checks the affected records after editing. It does not itself authorize new experiments, runtime tests, or broad fact-checking.

## Files

| Path | Purpose |
|---|---|
| [`SKILL.md`](SKILL.md) | Main entry, shared controls, and operation routing. |
| [`skills/`](skills/) | Init, tidy, and align operation entries. |
| [`references/state-files.md`](references/state-files.md) | File responsibilities, IDs, entry guidance, and version references. |
| [`references/workflow.md`](references/workflow.md) | Read, execute, fix, creation, tidy, alignment, and handoff workflows. |
| [`references/verification.md`](references/verification.md) | Implementation checks, outcome verification, and evidence boundaries. |
| [`references/recovery.md`](references/recovery.md) | State drift, interrupted work, conflicting sources, historical corrections, and missing files. |
| [`templates/`](templates/) | Templates for creating authorized project records. |
| [`agents/openai.yaml`](agents/openai.yaml) | Codex skill interface metadata. |

## Status and limits

Current tagged version: **0.4.0**.

Pacenote builds on the state-recording mechanisms of [nasa-skill](https://github.com/ycyopen/nasa-skill), a skill for Network and System Administration (NA/SA) coursework, and leaves out its course-specific system-operation rules. Development follows feedback from project use.

- The protocol does not guarantee correct facts, successful execution, or complete handoff.
- Agent loading and compliance vary by model, client, context, and configuration.
- State files can become stale; important claims still need current evidence.
- No initialization script, automatic alignment scheduler, or automated agent evaluation suite is currently included.
- Keep credentials and other sensitive information out of records shared with others.
