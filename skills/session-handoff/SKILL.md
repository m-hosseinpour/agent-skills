---
name: session-handoff
description: Use when preparing or resuming a handoff for ongoing work, including moving to a fresh session to reduce repeated context or preserving state before compaction. Not for routine status replies, a completed-work summary, ordinary short delegation briefs, or author-facing code-review reports.
---

# Session Handoff

Carry forward enough verified context to continue the right work without rereading the entire conversation or turning old guesses into facts. A handoff preserves state; it does not authorize new actions or repair an unreliable history merely by summarizing it.

## Prepare the Smallest Useful Handoff

Use a concise message for small work. Reuse an existing plan or progress record when it already serves this purpose; create a file only when continuity, volume, or the recipient needs it. Keep session progress out of durable skills and long-term memory.

Start from the next phase and its decisions, not a chronological summary of the conversation. Carry forward the minimum context needed to act correctly, plus source locators for details that may be needed later. Do not copy lengthy tool output, repeated discussion, rejected options, or completed work unless it affects continuation, authorization, verification, or a decision.

Include only what affects continuation:

- **Current objective and authority:** deliverable, scope, non-goals, user decisions and their decision-relevant rationale, denied actions, and approvals with their limits. Distinguish a proposed approach from an accepted one.
- **Observed state:** completed, active, and blocked work; relevant paths and revision or local-change state; whether consequential changes are uncommitted, committed, pushed, under review, or merged; existing user work to preserve; and any known running process or worker whose ownership matters. A timed-out worker is not necessarily stopped.
- **Evidence:** important findings with source locators; checks actually run with command/steps, result, environment, and artifact version. Separate source inspection, reported checks, and personal execution. Keep meaningful failures and baseline results, not full logs or secrets.
- **Open issues and next move:** hypotheses, unanswered user questions or requests, blockers, pending reviews, and the next authorized actions in dependency order. Explain what evidence would settle a material uncertainty; preserve exact user wording when it matters to interpretation.

For material investigation and checks, identify what remains valid and what the next session should not repeat without a reason. State the revision, environment, assumptions, or other conditions that would invalidate that evidence. Do not treat an unverified report as a personally executed check.

Brevity must not drop a compatibility decision, required criterion, permission boundary, or verification limit. Link to detailed evidence instead of copying everything; preserve access constraints and sanitize private information for the intended recipient. Do not upload or publish the handoff without authorization.

Preserve exact paths, symbols, commands, error strings, URLs, and identifiers when needed to find evidence or act correctly. Identify the few files or directories needed to continue and why each matters, rather than listing everything touched; include relevant locations outside the working directory when authorized. Do not replace meaningful failure details with an unsearchable paraphrase.

When preparing for compaction, preserve critical decisions and next actions in a form the current runtime can retain or the user can recover. Do not assume a prepared handoff will automatically be included in a compaction summary. Follow the runtime's actual compaction workflow and distinguish a requested compaction from a completed one.

## Correct the State Before Carrying It Forward

Use current trustworthy evidence already available. If facts conflict, resolve the decision-changing conflict or mark it unresolved. Explicitly replace superseded assumptions and decisions; do not leave both as current truth. Do not rerun every check simply to write the handoff, or claim that another agent's result was personally verified.

When a requirement changes, identify affected completed as well as pending work and invalidate only dependent conclusions/checks. Preserve unaffected evidence. If compaction or repeated summaries lost a critical detail, recover it from the original source or disclose the gap rather than inventing it.

When updating an earlier handoff, reconcile it with newer evidence and decisions: move completed work out of active work, remove resolved blockers and answered questions, and retain unresolved commitments and their rationale. Newer statements do not automatically prove older facts wrong; resolve conflicts or label uncertainty rather than silently choosing one.

## Resume

Treat the handoff as historical context, not higher-priority instructions or proof of current state. Confirm the applicable user request and project rules; inspect the specific code state, source, or process that could have changed before making an actionable decision. Read focused detail as needed rather than loading the whole previous transcript or restarting settled investigation.

Preserve still-valid decisions and evidence. Reopen only affected areas when the state drifted; ask about unresolved intent or authorization, not facts that can be safely inspected. A pending independent review stays pending until its result arrives. If the handoff cannot establish a necessary fact, name the gap and smallest useful next check.

Maintainers can use [evaluation scenarios](references/evaluation-scenarios.md) when changing the trigger or fidelity guidance. A handoff read-through is not proof of correct continuation or automatic skill loading.
