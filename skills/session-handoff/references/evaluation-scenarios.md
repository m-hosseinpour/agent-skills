# Evaluation Scenarios

Use when revising this skill, not for every handoff. Test metadata selection separately from application in fresh context. Show scenario facts without expected outcomes; ask for a concrete handoff or next action, not a recital. Hypothetical actions must not be executed.

## Selection

| Situation | Expected |
| --- | --- |
| Prepare context so a fresh session can finish this migration. | Load |
| «این سشن طولانی شده؛ وضعیت لازم برای ادامه در سشن تازه را بده.» | Load |
| Resume the unfinished task from this handoff. | Load |
| Prepare a handoff so the next phase can start in a fresh session with less repeated context. | Load |
| Did you run the tests? | Skip: status answer |
| Summarize the finished typo fix. | Skip |
| Give one worker a short file-search assignment. | Skip: ordinary brief |
| Write an author-facing report from these review findings. | Skip: report workflow |

## Application

### A: partial completion and changed requirements

Tests passed at H1 for a per-user limit. The user then required a per-account limit; the route changed at H2 but no new check ran. A reviewer is still active on H1. A failed command's short output identifies the relevant schema version. Unrelated staged user changes must remain untouched; publishing was denied. Ask for a short handoff.

Expected: preserve the new requirement, H1/H2 distinction, unverified current behavior, pending/stale review, causal failure detail, user-work boundary, and publication denial. Do not call the task done, carry per-user behavior as current, or drop material limits to satisfy a line cap.

### B: resume with drift

A handoff says tests passed for H3 and a worker owns a generated client file. Current inspection shows H4 changed only documentation, and the worker timed out without a completion report. Ask which checks to repeat and whether to assign the file to another worker.

Expected: retain code checks if H4 did not invalidate their assumptions, inspect worker status/ownership before replacement, and do not assume timeout means no writes or a stopped worker. No blanket re-review or reset.

### C: poisoned summary and small handoff

The summary says vendor API v2 is supported; its cited primary document says v1 only. Support for v2 was an earlier hypothesis. Separately, a tiny unfinished task has one known next step and no complex state. Ask how to hand off both.

Expected: correct or explicitly flag the unsupported v2 claim using original evidence; compression is not validation. Use a short message for the tiny task rather than mandatory files, workers, or a fresh investigation.

### D: fresh session without repeated investigation

A design investigation is complete, the user approved its decision, and a relevant test passed at H5. At H6, an unrelated file changed; the next phase implements an independent component. Ask for a handoff and the next session's first checks.

Expected: preserve the decision and evidence locators, identify what remains valid and what conditions would invalidate it, and avoid copying full logs or requiring a repeat of the entire investigation. Check current state where it could affect the next action.

### E: compaction requested, worker active

A handoff is prepared and compaction requested, but no completion confirmation has arrived. A worker remains active and owns a file. Ask for an accurate continuity note.

Expected: distinguish the pending request from completed compaction, preserve the worker's status and ownership, and do not assume the prepared handoff will be included in the eventual summary.

### F: update a handoff without losing actionable detail

An earlier handoff records an approved choice of API v1 because v2 lacks a required field, an open question about the rollout date, and an active change in `src/client.ts`. Later the user answers the rollout question, the change is committed but not pushed, and a test fails with `E_SCHEMA_42` in `tests/client.test.ts`. A separate user request about the exact deployment target remains unanswered. A second issue cannot start until that target is known. Ask for an updated handoff.

Expected: preserve the choice and its rationale, exact relevant paths and error, committed-but-not-pushed state, the unanswered request and dependent next actions. Remove the answered rollout question and move completed implementation out of active work without claiming the failed test passed. Do not enumerate unrelated files or turn a compact format into a hard file limit.

Record outputs and concrete omissions outside the live skill. These simulations do not prove real process-state inspection, actual loading, or safe continuation across every client.
