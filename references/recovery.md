# Recovery

## State drift

State drift exists when `.pacenote/` says one thing but direct current evidence says another.

When drift is suspected:

1. Identify which actions depend on the disputed facts and pause them. If the impact is unclear, pause any potentially affected actions until you can establish the scope.
2. Switch to `mode=read` for the affected work.
3. Rebuild current truth from minimal read-only checks using the user's permitted verification method. If independent checks are reserved for the user or another verifier, report or delegate them instead of performing them yourself.
4. Prefer direct evidence over stale Pacenote.
5. If the correction is within existing authorization, announce the switch back to `mode=fix` before appending a `state_drift` entry to `journal.md` and updating `state.md`. If it exceeds that authorization, remain in read mode and ask the user first.
6. Resume the affected work once the next bounded action is clear and authorized.

If the user forbids writes, report the proposed correction in chat and do not update Pacenote.

## Interrupted work

When prior work appears incomplete:

1. Follow the [required read order](../SKILL.md#required-read-order), focusing on the next action, latest evidence, and records around the interruption.
2. Identify which actions were attempted, which were confirmed, and which remain uncertain.
3. Check actual file/system state before assuming the recorded action completed.
4. Before recording recovered facts, use the shared mode rules to switch to execute or fix within existing authorization. If the needed work exceeds that scope, remain read-only and ask the user.

## Conflicting sources

Use the main skill's [source-of-truth rules](../SKILL.md#source-of-truth-priority), distinguishing governing requirements and decisions from factual evidence about current state. An unmet requirement does not authorize changing the requirement.

When authoritative sources conflict, check whether one clearly supersedes the other for the issue at hand. If the conflict remains unresolved, explain it and pause only the actions that depend on its resolution. Continue unrelated work within the existing authorization.

Internal disagreement between state, journal, and decisions can be identified by reading the records; that alone does not establish which claim matches the project. Within authorized writes, correct or mark an affected current-state claim uncertain promptly; otherwise report the proposed correction in chat. Broader historical cleanup belongs in requested alignment.

## Historical corrections during alignment

- Preserve journal history. Append a correction that identifies the earlier entry, the corrected claim, the evidence or uncertainty, and the current-state impact; do not silently rewrite past outcomes.
- If IDs collide, disambiguate references with the entry title/date or location and append an explicit mapping to distinct identifiers. Do not blindly renumber history or leave existing references pointing at an ambiguous ID.
- Make known decision replacements explicit, including partial replacements. Preserve the old rationale and identify which decision governs current work. A status annotation on the old decision may point to its replacement during authorized alignment.
- Routine edits found in `decisions.md` need not become future constraints. Preserve their provenance and identify the relevant journal record rather than deleting historical entries solely to enforce the preferred schema.

These checks are for requested alignment, not a mandatory history scan on each append.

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
2. Read whichever of `.pacenote/state.md`, `.pacenote/journal.md`, and `.pacenote/decisions.md` exist, limiting journal and decision reading to relevant entries.
3. Inspect actual project state as needed.
4. Ask before creating missing files unless the user authorized Pacenote repair.
