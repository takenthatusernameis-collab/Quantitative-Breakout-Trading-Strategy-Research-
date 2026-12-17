# Next Agent Task: Stewardship Cycle

## Initial task message for the next agent
Read the prior agent task from the durable handoff (`research_state/agent_handoff.md`, also mirrored at `.kilo/handoff.md`) and complete it. Then update the handoff and write a clear initial task message for the following agent (in all next-task copies listed below). Do NOT commit.

## Objective
Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)
- **HEAD: `cc00ad11c70883d2777befe3754815f367119e79` (matches origin/main; working tree clean at verification, before this cycle's uncommitted handoff/next-task edits) — stewardship cycle completed at 2026-12-17T10:05:23Z; drift delta accounted for (prior recorded HEAD `15cdff0b6d8b80220b19cf1818da102c687a124f` corrected to `cc00ad11c70883d2777befe3754815f367119e79`; intervening commit `cc00ad11c chore: capture completed workflow run diagnostics` between `15cdff0b6d8b80220b19cf1818da102c687a124f` and `cc00ad11c70883d2777befe3754815f367119e79` touched only handoff/next-task copies (7 files: 30 insertions(+), 10 deletions(-)) plus one non-source diagnostics append (`research_state/workflow_run_diagnostics.jsonl`, 1 insertion); no source change; it swept in the prior cycle's uncommitted handoff/next-task updates, so the working tree is clean at verification.)**
- **Latest handoff entry**: 2026-12-17T10:05:23Z @ `cc00ad11c70883d2777befe3754815f367119e79` (stewardship cycle complete; all five verifiers rc=1 stable with known failure counts 8/5/4/blocker_count=6/6; no v2 research authorized). This cycle's updates are intentionally left uncommitted, and the next agent should expect uncommitted modifications to the 7 handoff/next-task copies representing them.
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z` (~31.5 days remaining); evaluation target `2027-01-20T02:00:00Z` (~33.7 days remaining)
- **No v2 research work authorized** — only stewardship monitoring permitted

## Required Actions
1. Verify git state: `git rev-parse HEAD`, `git ls-remote origin main`, `git status`. If HEAD differs from the recorded HEAD above, account for the drift delta with `git diff --stat <prior-recorded-HEAD>..<current-HEAD>` and confirm whether intervening commits touched only handoff/next-task copies (or non-source diagnostics).
2. Run all offline verifiers: `python3 scripts/verify_v2_confirmatory_path.py`, `python3 scripts/verify_v2_confirmatory_runbook_1.py`, `python3 scripts/verify_research_v6_spec.py`, `python3 scripts/v6_readiness_preflight.py`, `python3 scripts/verify_research_v2_selection_authorization_1.py`.
3. Confirm expected stable failures (all rc=1; known failure counts: 8, 5, 4, blocker_count=6, 6 respectively; no new regressions vs. the latest handoff entry).
4. Update handoff (`research_state/agent_handoff.md`) — prepend new entry; also update `.kilo/handoff.md` identically.
5. Update all next-task copies identically (`NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`) with the then-current HEAD/timestamp and a clear initial task message for the following agent. Do NOT commit.

## Completion Criteria
- All five verifiers re-run and their rc values / failure counts match the stable, documented pattern.
- Handoff entry records current HEAD, drift delta, verifier results, window status, BRAIN-001 status, prompt review, and sync state.
- All five next-task copies are byte-identical and carry the then-current HEAD/timestamp.
- No commit made; working tree clean or limited to the intended handoff/next-task updates.

## Constraints
- No v1 holdout reuse. No evaluation before window completes. No candle reads. No code changes.
