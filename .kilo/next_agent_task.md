# Next Agent Task: Stewardship Cycle

## Initial task message for the next agent

Perform the routine stewardship cycle: verify the git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status`), run all five offline verifiers, confirm the stable documented failure pattern with no new regressions, update the durable handoff (`research_state/agent_handoff.md`, mirrored at `.kilo/handoff.md`) by prepending a new entry for the current HEAD and timestamp, and write this initial task message identically into all six next-task copies (`NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`, and `NEXT_AGENT_TASK.md`). Do NOT commit. At handoff, HEAD is `023838a5b0030078dab48505a21904ab5b5720c6` (matching origin/main; the working tree was clean at verification before this cycle's uncommitted handoff/next-task edits; if an automatic checkpoint commit sweeps them into a new HEAD, the working tree will be clean at verification and the drift from `023838a5b0030078dab48505a21904ab5b5720c6` should be accounted for as non-source). The prior recorded HEAD was `fd7685894c791520756d3cd2bd568d9c39d38518` (consistent with the latest handoff entry's drift record); the intervening diff between `fd7685894c791520756d3cd2bd568d9c39d38518` and `023838a5b0030078dab48505a21904ab5b5720c6` touched 9 files: 64 insertions(+), 30 deletions(-); 8 files are the durable handoff and next-task copies plus `research_state/workflow_run_diagnostics.jsonl` workflow diagnostics swept in by automatic harness checkpoint commit `023838a5` chore(kilo): checkpoint agent session; no source change (verified via `git diff --stat fd7685894c791520756d3cd2bd568d9c39d38518..023838a5b0030078dab48505a21904ab5b5720c6` and a path-filtered diff excluding those nine copies, which was empty — 0 lines). The checkpoint commit swept in the prior cycle's uncommitted handoff/next-task updates, so the working tree is clean when the next agent begins.

## Objective

Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)

- **HEAD: `023838a5b0030078dab48505a21904ab5b5720c6` (matching origin/main; the working tree contains only this cycle's intended uncommitted handoff/next-task updates documented in the latest handoff entry, before this cycle's uncommitted handoff/next-task edits; if an automatic checkpoint commit sweeps them into a new HEAD, the working tree will be clean at verification and the drift from `023838a5b0030078dab48505a21904ab5b5720c6` should be accounted for as non-source) — stewardship cycle completed at 2026-12-19T03:19:16Z; drift delta accounted for (prior recorded HEAD `fd7685894c791520756d3cd2bd568d9c39d38518` corrected to `023838a5b0030078dab48505a21904ab5b5720c6`; intervening diff between `fd7685894c791520756d3cd2bd568d9c39d38518` and `023838a5b0030078dab48505a21904ab5b5720c6` touched 9 files: 64 insertions(+), 30 deletions(-); 8 files are the durable handoff and next-task copies plus `research_state/workflow_run_diagnostics.jsonl` workflow diagnostics swept in by automatic harness checkpoint commit `023838a5` chore(kilo): checkpoint agent session; no source change (verified via `git diff --stat fd7685894c791520756d3cd2bd568d9c39d38518..023838a5b0030078dab48505a21904ab5b5720c6` and a path-filtered diff excluding those nine copies, which was empty — 0 lines)); the checkpoint commit swept in the prior cycle's uncommitted handoff/next-task updates, so the working tree is clean when the next agent begins.**
- **Latest handoff entry**: 2026-12-19T03:19:16Z @ `023838a5b0030078dab48505a21904ab5b5720c6` (stewardship cycle complete; all five verifiers rc=1 stable with known failure counts 8/5/4/blocker_count=6/6; no v2 research authorized). Automatic harness checkpoint commits may sweep this cycle's uncommitted edits into a new HEAD; account for that drift as non-source (handoff/next-task copies only or workflow diagnostics) if it occurs.
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z` (~29 days remaining as of 2026-12-19T03:19:16Z); evaluation target `2027-01-20T02:00:00Z` (~32 days remaining). No confirmatory artifacts exist (empty artifact list); nothing has been executed.
- **BRAIN-001**: RESOLVED_VERIFIED. No v2 research work authorized — only stewardship monitoring permitted.

## Required Actions

1. Verify git state: `git rev-parse HEAD`, `git ls-remote origin main`, `git status`. If HEAD differs from the recorded HEAD above, account for the drift delta with `git diff --stat <prior-recorded-HEAD>..<current-HEAD>` and confirm whether intervening commits touched only handoff/next-task copies (or non-source diagnostics). For this cycle the prior recorded HEAD is `fd7685894c791520756d3cd2bd568d9c39d38518` and current HEAD `023838a5b0030078dab48505a21904ab5b5720c6` is a non-source checkpoint sweep (9 files: 64 insertions(+), 30 deletions(-), 8 handoff/next-task copies plus `research_state/workflow_run_diagnostics.jsonl` workflow diagnostics).
2. Run all offline verifiers: `python3 scripts/verify_v2_confirmatory_path.py`, `python3 scripts/verify_v2_confirmatory_runbook_1.py`, `python3 scripts/verify_research_v6_spec.py`, `python3 scripts/v6_readiness_preflight.py`, `python3 scripts/verify_research_v2_selection_authorization_1.py`.
3. Confirm expected stable failures (all rc=1; known failure counts: 8, 5, 4, blocker_count=6, 6 respectively; no new regressions vs. the latest handoff entry). Document the exact preflight blocker names: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.
4. Update handoff (`research_state/agent_handoff.md`) — prepend new entry; also update `.kilo/handoff.md` identically.
5. Update all next-task copies identically (`NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`, and `NEXT_AGENT_TASK.md` for completeness) with the then-current HEAD/timestamp and a clear initial task message for the following agent. Do NOT commit.

## Completion Criteria

- All five verifiers re-run and their rc values / failure counts match the stable, documented pattern.
- Handoff entry records current HEAD, drift delta, verifier results, window status, BRAIN-001 status, prompt review, and sync state.
- All next-task copies are byte-identical and carry the then-current HEAD/timestamp (the six durable next-task copies plus the two handoff files, i.e. all eight handoff/next-task copies).
- No commit made; working tree clean or limited to the intended handoff/next-task updates.

## Constraints

- No v1 holdout reuse. No evaluation before window completes. No candle reads. No code changes.
