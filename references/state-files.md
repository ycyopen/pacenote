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

- overall goal, design intent still in effect, and user requirements;
- current segment objective and bounded endpoint, if any;
- current project state;
- known facts with evidence refs;
- open blockers and uncertainty;
- latest verification status;
- next recommended action;
- locations and responsibilities of relevant working records, if any.

Keep each topic focused on its current status. Remove resolved blockers, superseded next actions, and completed-event details that no longer affect current work, after ensuring their history is preserved in the journal or the responsible project record. Retain relevant completion status, constraints, uncertainty, and evidence references.

Record a user requirement when the user states it as a requirement or confirms it, and tell the user explicitly that it was recorded and with what scope. When a remark is ambiguous and treating it as a lasting requirement would materially affect future work, ask the user before recording it as such. Note each requirement's scope and source.

Keep an interpretation with the data it interprets, in the responsible record, labelled with who made it; it is a reference, and the data prevails. State carries the current conclusion in one line with a pointer. Without a separate record, put a short interpretation in the journal entry's results, labelled the same way.

When a record set is retired, mark the top of its state as archived with the date and successor location.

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

## Templates and entry guidance

For authorized creation, use the maintained templates rather than duplicating their schemas here:

- [State template](../templates/state.template.md): overall goal, current segment, state, evidence, uncertainty, and next action; include record locations and responsibilities only when relevant.
- [Journal template](../templates/journal.template.md): entry ID and timestamp, type, actor, objective, actions, evidence, results, state impact, and decision-update summary.
- [Decisions template](../templates/decisions.template.md): decision and rationale, with a related journal reference when applicable. Use optional fields only when they add future value.
