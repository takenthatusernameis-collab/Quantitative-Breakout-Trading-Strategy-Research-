# Next Agent Task: Stewardship Cycle

## Initial task message for the next agent
Read the prior agent task from the durable handoff (`research_state/agent_handoff.md`, also mirrored at `.kilo/handoff.md`) and complete it. Then update the handoff and write a clear initial task message for the following agent (in all next-task copies listed below). Do NOT commit.

## Objective
Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)
- **HEAD: `3f6f3c9c0e2d49ea0cc3a163b435e13be1546d44` (matches origin/main; working tree clean at verification, before this cycle's uncommitted handoff/next-task edits) — stewardship cycle completed at 2026-12-17T16:39:49Z; drift delta accounted for (prior recorded HEAD `7c29170ca917e26f2deaa0994736315279624956` corrected to `3f6f3c9c0e2d49ea0cc3a163b435e13be1546d44`; intervening commits between `7c29170ca917e26f2deaa0994736315279624956` and `3f6f3c9c0e2d49ea0cc3a163b435e13be1546d44`: `c08c4855e chore(kilo): checkpoint agent session` touched only handoff/next-task copies (7 files: 35 insertions(+), 15 deletions(-)); `3f6f3c9c0 chore: capture completed workflow run diagnostics` added `research_state/workflow_run_diagnostics.jsonl` (1 line, non-source diagnostic); no source change; they swept in the prior cycle's uncommitted handoff/next-task updates, so the working tree is clean at verification.)**
- **Latest handoff entry**: 2026-12-17T16:39:49Z @ `3f6f3c9c0e2d49ea0cc3a163b435e13be1546d44` (stewardship cycle complete; all five verifiers rc=1 stable with known failure counts 8/5/4/blocker_count=6/6; no v2 research authorized). This cycle's updates are intentionally left uncommitted, and the next agent should expect uncommitted modifications to the 7 handoff/next-task copies representing them.
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z` (~31 days remaining); evaluation target `2027-01-20T02:00:00Z` (~33.5 days remaining)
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
