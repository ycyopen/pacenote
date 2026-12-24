# Pacenote

**Pace notes for AI agents.**

Know where the project stands, how it got there, and where to go next, even after a new session, a switch to another agent, or context compaction.

[繁體中文](README.zh-TW.md)

## Introduction

Pacenote maintains project history and current state through structured Markdown records, supporting agent handoff, continuity across sessions, and recovery.

It suits projects that take more than one conversation to finish, including work outside software development. Small tasks you can settle in a single chat usually don't need it.

## Purpose

Pacenote has three main purposes:

- Remember: keep goals, requirements, current state, and next steps without relying only on the conversation or a compacted summary.
- Understand what happened: see what an agent changed, why, and whether it was verified. When something breaks, trace it back to where it started and fix it from there.
- Correct course: following the wrong pace notes still takes you the wrong way. At a new phase, or when new evidence appears, check whether earlier decisions and constraints still apply. Changing a user's decision requires their approval.

Pacenote aims to stay general and lightweight. Projects can keep their own plans or experiment logs and describe what each one covers in `state.md`.

## Workflow and features

### State files

Records live in the project's `.pacenote/` directory. The design is inspired by state machines: along with the current state, it records the changes in between and the reasons for them.

- `state.md`: goals, current state, open issues, and next steps.
- `journal.md`: append-only record of work done, evidence, and results.
- `decisions.md`: decisions that affect later work, with their reasons and scope.

When the records disagree with the actual project, the evidence in the project takes priority.

Git tracks changes to the code; Pacenote tracks how the project got to where it is. They serve different purposes, and Pacenote also works without Git.

### Default workflow

1. Read the current state and the relevant history and decisions.
2. Check the actual project to see whether the records are out of date.
3. Explain what will be done and what will be changed.
4. Work within the authorized scope.
5. Confirm the changes landed and verify the result.
6. Update the records and note anything not yet verified.

Checking status or discussing the project does not modify files. Changes stay within the scope the user authorized, and the agent asks before going beyond it.

### Other operations

Records are updated during normal work. Use these when needed:

- `init`: create the project records.
- `tidy`: bring the records up to date and condense them.
- `align`: check all records for contradictions and for differences from the actual project.

## Installation

Works with Claude Code, Codex, and other agents that support skills.

Paste this to your agent:

```text
Install this skill for me: https://github.com/ycyopen/pacenote
```

Or install it from the command line:

```bash
npx skills add ycyopen/pacenote
```

## Usage

```text
Set up pacenote for this project
```

```text
Read pacenote and tell me the current state and next steps
```

```text
The context was just compacted. Reread pacenote before continuing
```

```text
Update pacenote with the results we just got
```

```text
Tidy pacenote. I'm about to hand this over to another agent
```

## Files and other notes

| Path | Purpose |
|---|---|
| [`SKILL.md`](SKILL.md) | Main rules. |
| [`skills/`](skills/) | Entry points for `init`, `tidy`, and `align`. |
| [`references/`](references/) | Detailed rules for workflow, state files, verification, and recovery. |
| [`templates/`](templates/) | State file templates. |

### Known issues and limitations

- Agents sometimes forget to update the records. Remind them or check at the end of each stage.
- Long-running work can drift from its original goal. A wrong judgment, once recorded, can also mislead later agents, so review the direction when moving to a new phase.
- `state.md` tends to grow in long projects and needs an occasional `tidy`.
- Agents may not follow every rule, and behavior varies between models and clients.
- Records can be outdated or wrong. Verify important information.
- Pacenote only keeps records. It does not restore files or systems automatically.
- Do not put passwords, tokens, or other sensitive information in the records.

Pacenote builds on the state-recording approach of [nasa-skill](https://github.com/ycyopen/nasa-skill), without its course-specific rules.

License: [MIT](LICENSE)
