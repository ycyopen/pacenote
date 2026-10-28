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

- `state.md`: current objective, progress, known facts, uncertainty, verification status, and next action.
- `journal.md`: work checkpoints, evidence, results, failed attempts, and partial progress.
- `decisions.md`: choices that affect later work, their rationale and trade-offs, and replacements of earlier decisions.

These files form the project's **Project Control Block**, a term borrowed from operating systems. An agent saves enough state for another session to resume work, summarizing actions and results rather than copying the entire chat or command output.

Keep additional working records wherever the project already maintains them. State describes their locations, responsibilities, and update conditions. Agents use this description alongside existing project conventions to find and maintain relevant records. Discuss new arrangements before adopting them when neither conventions nor the user's request establish them.

### Default workflow

1. Read the current state, relevant journal entries, and applicable decisions.
2. Check the actual project evidence needed for the request.
3. State the mode, intended action, and scope before working.
4. Perform authorized work toward a bounded objective.
5. Confirm that changes landed and verify the outcome, or report pending or delegated verification.
6. Keep affected state current, record meaningful checkpoints, and preserve decisions when they matter.

Keep state current during the work, including after failed or interrupted attempts. Request document alignment when you need a review of record consistency and completeness, rather than running one after each turn or handoff.

### Usage modes and authorization

| Mode | Purpose |
|---|---|
| `mode=read` | Inspect and report without modifying project files. |
| `mode=execute` | Implement an explicitly authorized, bounded objective. |
| `mode=fix` | Repair an evidenced failure, state drift, or interrupted work within an explicitly authorized scope. |

Finding a problem does not authorize fixing it. During authorized implementation or repair, the agent maintains existing Pacenote records unless the user restricts those edits. Creating a new `.pacenote/` requires explicit approval.

### Verification and recovery

The agent checks both whether the intended change landed and whether it achieved the required result. If the user or an external verifier must perform a check, the agent records it as pending until evidence returns.

Records do not override direct evidence or authoritative project requirements. If they disagree with the actual project state, the agent investigates the discrepancy and corrects records only within its write authorization.

### Git references

Git tracks file versions; Pacenote tracks semantic project state. Pacenote maintenance does not depend on committing changes, and using the skill does not authorize a Git commit.

When committing, record the Git commit SHA in the journal. Include a reference Git commit in state when it helps handoff or identifies the version tested. Record test results separately from Git commit results.

Using Pacenote does not require putting `.pacenote/` in Git.

## Installation

Place this repository in the skill directory configured for your agent client, using `pacenote` as the skill folder name. Keep `SKILL.md`, `references/`, `templates/`, and `agents/` together.

The skill directory contains reusable instructions. Each project's `.pacenote/` contains its own records.

For a client without native skill loading, ask it to read this repository's [`SKILL.md`](SKILL.md) before using the protocol.

### Update

For a manual Git clone, update the installed skill with:

```bash
git -C <pacenote-skill-directory> pull --ff-only
```

Review local skill edits before updating. Updating the skill does not automatically rewrite existing project records.

## Usage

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

## Files

| Path | Purpose |
|---|---|
| [`SKILL.md`](SKILL.md) | Runtime instructions and core controls. |
| [`references/state-files.md`](references/state-files.md) | File responsibilities, entry formats, and version references. |
| [`references/workflow.md`](references/workflow.md) | Read, execute, fix, creation, and alignment workflows. |
| [`references/verification.md`](references/verification.md) | Implementation checks, outcome verification, and evidence boundaries. |
| [`references/recovery.md`](references/recovery.md) | Handoff, interrupted work, state drift, and historical corrections. |
| [`templates/`](templates/) | Templates for creating authorized project records. |
| [`agents/openai.yaml`](agents/openai.yaml) | Codex skill interface metadata. |

## Status and limits

Current tagged version: **0.2.0**.

Pacenote builds on the state-recording mechanisms of the NASA coursework skill and leaves out its course-specific system-operation rules. Development follows feedback from project use.

- The protocol does not guarantee correct facts, successful execution, or complete handoff.
- Agent loading and compliance vary by model, client, context, and configuration.
- State files can become stale; important claims still need current evidence.
- No initialization script, automatic alignment scheduler, or automated agent evaluation suite is currently included.
- Keep credentials and other sensitive information out of records shared with others.
