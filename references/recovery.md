# Recovery

## State drift

State drift exists when `.pacenote/` says one thing but direct current evidence says another.

When drift is suspected:

1. Stop broad edits.
2. Switch to `mode=read`.
3. Rebuild current truth from minimal read-only checks.
4. Prefer direct evidence over stale Pacenote.
5. If writes are authorized, append a `state_drift` entry to `journal.md` and update `state.md`.
6. Continue only after the next bounded action is clear.

If the user forbids writes, report the proposed correction in chat and do not update Pacenote.

## Interrupted work

When prior work appears incomplete:

1. Read `state.md` next action and latest evidence.
2. Read recent `journal.md` entries around the interruption.
3. Check actual file/system state before assuming the recorded action completed.
4. Record the recovered truth before continuing if writes are authorized.

## Conflicting sources

Use this priority:

1. Direct current evidence.
2. Authoritative project sources.
3. Current `state.md`.
4. Historical `journal.md` and `decisions.md`.
5. Chat memory or assumptions.

When two authoritative project sources conflict, stop and report the conflict unless one source clearly supersedes the other.

## Git-aware recovery

If the project is a git repo:

- inspect `git status --short` before and after meaningful changes;
- inspect diffs or recent commits when needed;
- never use destructive resets unless the user explicitly asks.

If the project is not a git repo:

- rely on Pacenote plus actual files as durable state;
- keep changes small and evidence-rich.

## Missing Pacenote files

If `.pacenote/` exists but one of the three files is missing:

1. Treat the Project Control Block as incomplete.
2. Read the files that exist.
3. Inspect actual project state as needed.
4. Ask before creating missing files unless the user authorized Pacenote repair.
