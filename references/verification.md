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

Follow the user's specified fact-checking method. When checks are reserved for the user or a named external verifier, report the required scope or delegate only as authorized; do not independently run those checks. Keep the result pending until evidence returns.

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

## Evidence boundaries

Record test results separately from Git commit results. If tests were not run, say so; a successful Git commit must not be reported as passing tests.

Verification evidence must identify the artifact or version checked. Evidence from another copy applies only when the relevant contents and execution conditions match the deliverable. After changes, reassess which checks remain applicable and report unverified differences.

Distinguish a change landing, selected tests passing, a real workflow being verified, and the overall objective being met. Record which level the available evidence supports, with the relevant revision, artifact, dataset, or execution context when needed. Historical results are not fresh verification after later changes.

Keep important observations separate from interpretations. A hypothesis, causal explanation, or projected consequence does not become a verified fact by being copied into state or decisions. Preserve conflicting or insufficient evidence as uncertainty.

Describe results within the tested scope (for example, the reviewed cases passed), not as universal guarantees such as all errors eliminated. Completing document alignment establishes record consistency and completeness only to the reviewed scope; it does not complete pending factual or runtime verification.
