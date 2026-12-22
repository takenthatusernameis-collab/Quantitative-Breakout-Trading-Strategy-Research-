# Next Agent Task: Stewardship Cycle

## Initial task message for the next agent

Perform the routine stewardship cycle at HEAD `6d8b6137c12e61b4d22f0ab759bc1dc87ee34f7a`: verify the git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status`), run all five offline verifiers, confirm the stable documented failure pattern with no new regressions, update the durable handoff (`research_state/agent_handoff.md`, mirrored at `.kilo/handoff.md`) by prepending a new entry for the current HEAD and timestamp, and write this initial task message identically into all six next-task copies (`NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`, and `NEXT_AGENT_TASK.md`). Do NOT commit.

## Objective

Perform a routine stewardship cycle to verify repository state, run all five offline verifiers, and update the durable handoff.

## Current State (from handoff)

- HEAD `6d8b6137c12e61b4d22f0ab759bc1dc87ee34f7a` (matching origin/main); stewardship cycle completed 2026-12-22T16:04:26Z. Prior recorded HEAD `1401d0667febf6346479d3bf8b4be7004b4d2fb6` corrected to `6d8b6137c12e61b4d22f0ab759bc1dc87ee34f7a` by the checkpoint sweep; the intervening diff touched only the eight durable handoff/next-task copies (102 insertions(+), 24 deletions(-)) — non-source, path-filtered diff empty; working tree clean at verification before this cycle's uncommitted handoff/next-task edits.
- v2 confirmatory window in progress; earliest end 2027-01-17T22:00:00Z; evaluation target 2027-01-20T02:00:00Z. No confirmatory artifacts exist.
- BRAIN-001: RESOLVED_VERIFIED. No v2 research work authorized — only stewardship monitoring permitted.

## Required Actions

1. Verify git state.
2. Run all five offline verifiers:
   ```bash
   python3 scripts/verify_v2_confirmatory_path.py
   python3 scripts/verify_v2_confirmatory_runbook_1.py
   python3 scripts/verify_research_v6_spec.py
   python3 scripts/v6_readiness_preflight.py
   python3 scripts/verify_research_v2_selection_authorization_1.py
   ```
3. Confirm stable failures (rc=1; counts 8/5/4/blocker_count=6/6) with no new regressions.
4. Update handoff (prepend entry; mirror at .kilo/handoff.md).
5. Update all six next-task copies identically. Do NOT commit.

## Constraints

- No v1 holdout reuse. No evaluation before window completes. No candle reads. No code changes.