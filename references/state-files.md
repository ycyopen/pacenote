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
- next recommended action.

Do not make `state.md` a full history. Move sequence and evidence detail to `journal.md`.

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

### `decisions.md`

Answer: "Why did we choose this path?"

Record only durable decisions: choices that affect future work, architecture, recovery, verification, user preferences, project constraints, or known traps.

Do not record routine implementation choices, obvious edits, or details fully explained by the diff.

## IDs and timestamps

- Journal entries: `T0001`, `T0002`, ...
- Decision entries: `D0001`, `D0002`, ...
- Timestamp: ISO-8601 with timezone when practical.
- Use `Related journal: T####` when a decision comes from a specific action.

## Suggested sections

### `state.md`

```md
# Pacenote State

## Current objective

## Current state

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
- Alternatives considered:
- Consequences:
- Revisit when:
```

Keep `Decision`, `Rationale`, and `Related journal` as the normal minimum. Use optional fields only when they add future value.
