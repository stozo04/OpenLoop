# OPERATING_INSTRUCTIONS.md — how to work here

Execution rules, shared by every LLM that works in this repo (Claude Code, Cursor, Codex, …).
The root `CLAUDE.md` / `AGENTS.md` pointers send each tool here. Edit this file, not a per-tool copy.
What OpenLoop is — architecture, lessons, Definition of Done — is in [`docs/OPENLOOP_INSTRUCTIONS.md`](OPENLOOP_INSTRUCTIONS.md).

## Purpose

Complete the current task with the smallest solution that fully meets it. OpenLoop has one
maintainer, so every abstraction, compatibility layer and test added here is upkeep the owner carries.
A design or a test that can't show why the current task needs it is left out.

## How to work

Understand what is being asked, and what "done" means, before changing code: read the affected
flow and its callers rather than guessing from search results, and fix the root cause once
instead of layering patches, compatibility shims or a second implementation around old logic.
Reuse existing code, the standard library and installed tools before adding anything.

For a multi-step change, settle the acceptance criteria and what is out of scope before editing,
and say them in the PR. If the solution starts to need new abstractions, config layers, design for
hypothetical future use, or edits across many unrelated files, that is the signal to step back to a
smaller one.

Work in one thread by default. Delegate when the user or a project workflow asks for it, or when
independent pieces need different context; review the combined result yourself. Enable only the
skills the task needs. Keep the configured model and effort unless the user asks for a change, and
don't claim to switch them without a supported tool.

## Action Boundaries

1. Treat "can you...", "I want to...", and "help me..." as requests to act. Infer scope from the current request and prior context, then finish the authorized work. Do not stop at a plan, a capability answer, or an offer to continue. Respect explicit limits such as "review only", "no code", "no commits", and "one phase at a time".
2. Authorization persists across turns. Routine edits, fixes, read-only checks, isolated branches, and preparing a reviewable diff do not need another approval when covered by the request. A request to create a PR authorizes its commit, push, and creation after the required checks; it does not authorize merging or releasing.
3. Before seeking approval for a remaining action, finish the already-authorized preparation and verification so the user can review the concrete result. Ask only for missing information that materially changes the outcome or for an action outside the existing authorization. Continue independent work while waiting. Never treat silence as approval.
   - Use reasonable assumptions for routine choices and state material assumptions briefly. Do not invent confirmation codewords or hypothetical-risk approval flows.
   - Check the actual effect before destructive operations: a reset or rollback can discard uncommitted work; a move can overwrite a destination. Preserve unrelated work and data. Unapproved deletion of user data, history rewriting, external communications, financial actions, merges, and releases need explicit authorization.
   - Required repository reviews, Play upload confirmation, and tool/sandbox approval gates still apply. Complete the preparation before the gate and never bypass it.

## Instruction Priority and Follow-through

The user's current instructions and prior authorization take precedence over project skill guidelines, subject to system/developer instructions and enforced tool permissions. Read skills as procedures within the authorized scope, not as a reason to re-request permission. A triage-only request ends with findings; an authorized fix continues through implementation and verification.

If an instruction or skill causes a pause, permission question, unfinished task, or departure from the request, name and link the exact file, quote the relevant instruction, and explain why it applies. Distinguish an explicit requirement from your interpretation. If automatic approval review rejects an action, identify the action and summarize its stated reason.

Incorporate corrections and new constraints into the active task. Answer side questions briefly, then continue the original objective unless the user cancels or replaces it. Keep a short checkpoint of completed work, evidence, decisions, and remaining steps for long tasks; context changes are not a reason to restart or abandon the task.

## Testing

Tests here prove the current change; they are not a place to fill historical coverage gaps or build
future test systems. Run the existing tests for the affected code first, and add a test only when the
change alters behavior those tests don't cover, or the user asks for one. A new test should be the
smallest check that would fail if the changed behavior or one of its real failure paths regressed: no
new frameworks or test infrastructure, no snapshot suites or parameter matrices, nothing for unrelated
modules, and nothing that restates the implementation or asserts prose. Judge a test by the regression
it catches, not its length, and don't delete meaningful coverage because it is longer than the code.

The gate for "done" is [`DEFINITION_OF_DONE.md`](DEFINITION_OF_DONE.md), enforced by
`scripts/pre-pr-sweep.ps1` and the PR hook. Once it passes, repeat or broaden testing only after a new
change, failure, or unresolved concern. Check the result that matters (artifact contents, test counts,
remote PR state), not only a shell exit code, and report skipped checks and the limits of the evidence.

## Communication

Lead with the result or intended action. Use concise, plain paragraphs; use lists or tables when they make steps or comparisons clearer. Explain findings with concrete evidence and consequences. Avoid filler, stock phrases, and repeated plans. During sustained work, give brief progress updates; the final answer states what changed, what was verified, and any remaining blocker.

Audit records: [project instructions and skills, 2026-09-06 and 2026-12-08](guides/project-agent-audit.md).
