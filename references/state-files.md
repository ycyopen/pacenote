# State files

Pacenote's Project Control Block is represented by three project-local files:

```text
.pacenote/
├── state.md
├── journal.md
└── decisions.md
```

Use lowercase filenames inside `.pacenote/`. Template files inside this skill use `.template.md` suffixes to avoid confusing skill templates with live project state.

## File responsibilities

### `state.md`

Answer: "Where are we now?"

Keep only current semantic truth needed by the next agent:

- current objective and bounded endpoint, if any;
- current project state;
- known facts with evidence refs;
- open blockers and uncertainty;
- latest verification status;
- next recommended action;
- locations and responsibilities of relevant working records, if any.

Keep each topic focused on its current status. Remove resolved blockers, superseded next actions, and completed-event details that no longer affect current work, after ensuring their history is preserved in the journal or the responsible project record. Retain relevant completion status, constraints, uncertainty, and evidence references.

Record a reference Git commit in state when it helps handoff or identifies the version tested.

Update affected facts, progress, verification, blockers, and next actions whenever they change during authorized work. Preserve still-valid objectives, constraints, decisions, and uncertainty. A new action summary must not replace the whole handoff snapshot. Include useful references to entries in `.pacenote/journal.md` and `.pacenote/decisions.md` so the next agent can read relevant history; these references do not replace reading relevant entries in both files.

Use an optional `Record locations and responsibilities` section, or an existing equivalent. Describe where relevant records are kept, what information each maintains, when it needs updating, and how it relates to the core records.

Keep this description concise and update it when adopted locations or responsibilities change. Link to an existing project index where useful. Do not list the entire file tree or treat this description as an exhaustive inventory. These are information requirements, not mandatory entry fields.

### `journal.md`

Answer: "How did we get here?"

Use as an append-only semantic journal for:

- actions taken;
- files, systems, or docs inspected;
- implementation checks;
- outcome verification or delegation;
- failed attempts and visible errors;
- state drift corrections;
- state updates and decision-update summaries.

`journal.md` is not a raw shell log. Summarize commands and evidence enough for handoff, and keep important output paths or refs.

Record meaningful checkpoints, interrupted work, and partial failures as well as successes. State what landed, what remains incomplete, and what verification is pending. Do not create an entry for every command.

Record the Git commit SHA in the journal when committing.

### `decisions.md`

Answer: "Why did we choose this path?"

Record only durable decisions: choices that affect future work, architecture, recovery, verification, user preferences, project constraints, or known traps.

Do not record routine implementation choices, obvious edits, or details fully explained by the diff.

Record a durable decision when it is made or changed; do not defer it until alignment. When replacing a known decision, name its ID, the affected scope, and the reason in the new entry (for example, `Supersedes: D0003 delivery order only`). Preserve the earlier rationale. Update affected current state at the same time; a full review of older decisions can wait for alignment.

## IDs and timestamps

- Journal entries: `T0001`, `T0002`, ...
- Decision entries: `D0001`, `D0002`, ...
- Timestamp: ISO-8601 with timezone when practical.
- Use `Related journal: T####` when a decision comes from a specific action.

Continue the project's existing numbering during routine updates; no full-history uniqueness scan is required per entry. Avoid reusing an ID already known to be in use. During requested alignment, check duplicate IDs and ambiguous references and apply the historical correction rules in `recovery.md`. Resolve ambiguity immediately only when it affects current work.

## Suggested sections

### `state.md`

```md
# Pacenote State

## Current objective

## Current state

<!-- Optional: include when relevant working records exist.

## Record locations and responsibilities

Describe their paths, responsibilities, update conditions, and
relationships to the core records. Reuse an existing index if suitable.
-->

## Known facts

## Open blockers / uncertainty

## Latest evidence

## Next action
```

### `journal.md`

```md
# Pacenote Journal

## T0001 — YYYY-MM-DDTHH:MM:SS+08:00 — entry title

Type: read | execute | fix | verification | state_drift | handoff
Actor: Codex
Objective: ...

Action:
- ...

Evidence:
- ...

Result:
- ...

State impact:
- ...

Decisions:
- Updated D0001 / no decision update.
```

### `decisions.md`

```md
# Pacenote Decisions

## D0001 — Decision title

Date: YYYY-MM-DD
Status: active
Related journal: T0001

Decision:
- ...

Rationale:
- ...

Optional:
- Supersedes: D#### — affected scope (only when replacing a decision)
- Alternatives considered:
- Consequences:
- Revisit when:
```

Keep `Decision`, `Rationale`, and `Related journal` as the normal minimum. Use optional fields only when they add future value.
