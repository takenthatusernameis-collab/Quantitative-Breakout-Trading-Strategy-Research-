# Next Agent Task: Stewardship Cycle

## Initial task message for the next agent
Read the prior agent task from the durable handoff (`research_state/agent_handoff.md`, also mirrored at `.kilo/handoff.md`) and complete it. Then update the handoff and write a clear initial task message for the following agent (in all next-task copies listed below). Do NOT commit.

## Objective
Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)
- **HEAD: `1db1f800848ad23a01f93d9b656eabdebeac2abd` (matches origin/main; working tree clean at verification) — stewardship cycle completed at 2026-12-16T16:46:12Z; drift delta accounted for (prior recorded HEAD `ebf38f367e50c51fd054a4f8cb22c6e9eff9d29a` corrected)**
- **Latest handoff entry**: 2026-12-16T16:46:12Z @ `1db1f800848ad23a01f93d9b656eabdebeac2abd` (stewardship cycle complete; all five verifiers rc=1 stable; no v2 research authorized)
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z` (~32 days remaining); evaluation target `2027-01-20T02:00:00Z` (~34 days remaining)
- **No v2 research work authorized** — only stewardship monitoring permitted

## Required Actions
1. Verify git state: `git rev-parse HEAD`, `git ls-remote origin main`, `git status`. If HEAD differs from the recorded HEAD above, account for the drift delta with `git diff --stat <prior-recorded-HEAD>..<current-HEAD>` and confirm whether intervening commits touched only handoff/next-task copies (or non-source diagnostics).
2. Run all offline verifiers: `python3 scripts/verify_v2_confirmatory_path.py`, `python3 scripts/verify_v2_confirmatory_runbook_1.py`, `python3 scripts/verify_research_v6_spec.py`, `python3 scripts/v6_readiness_preflight.py`, `python3 scripts/verify_research_v2_selection_authorization_1.py`.
3. Confirm expected stable failures (all rc=1, no new regressions vs. the latest handoff entry).
4. Update handoff (`research_state/agent_handoff.md`) — prepend new entry; also update `.kilo/handoff.md` identically.
5. Update all next-task copies identically (`NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`) with the then-current HEAD/timestamp and a clear initial task message for the following agent. Do NOT commit.

## Constraints
- No v1 holdout reuse. No evaluation before window completes. No candle reads. No code changes.
