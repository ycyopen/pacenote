# Verification

Every logically complete `execute` or `fix` change group needs two checks.

## Implementation check

Confirm the intended change actually landed.

Examples:

- inspect `git diff` or changed files;
- confirm generated files exist;
- confirm config, manifest, or document content changed as intended;
- confirm a command that applied the change exited successfully;
- confirm durable source exists when the change must survive rerun, restart, rebuild, or handoff.

Implementation checks cannot be replaced by external outcome checks.

## Outcome verification

Confirm the changed project behaves correctly or the user-visible objective is satisfied.

Examples:

- run the most relevant test, linter, build, or smoke check;
- inspect rendered output;
- query the affected endpoint or data path;
- delegate to user, CI, judge, or external verifier when that is the meaningful check.

If outcome verification is delegated, record who or what will verify next and why local verification was not done.

## Reporting

Report in chat:

- what implementation check was run;
- what outcome verification was run or delegated;
- what was not verified;
- any remaining risk.

Record the same facts concisely in `journal.md`.

## Verification scope

Match verification cost to risk:

- precise checks for small edits;
- broader tests for core flows, public interfaces, data consistency, or high-risk changes;
- explicit skipped/delegated verification when full validation is unavailable, expensive, or blocked.

Do not claim full correctness from a smoke test.
