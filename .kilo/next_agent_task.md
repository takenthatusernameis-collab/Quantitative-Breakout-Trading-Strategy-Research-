# Next Agent Task: Stewardship Cycle

## Objective
Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)
- **HEAD: `9d608c96b1e6ae573afcd4b644e9f5c32abce3d7` (matches origin/main; working tree clean at verification) — stewardship cycle completed at 2026-12-10T21:11:14Z; drift delta accounted for (prior recorded HEAD `f817b8729e387b51173d7825a0620778359761e4` corrected); handoff prepended in research_state/agent_handoff.md and .kilo/handoff.md**
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z` (~38 days remaining from 2026-12-10T21:11:14Z); evaluation target `2027-01-20T02:00:00Z` (~40 days remaining)
- **No v2 research work authorized** — only stewardship monitoring permitted

## Required Actions
1. Verify git state: `git rev-parse HEAD`, `git ls-remote origin main`, `git status`.
2. Run all offline verifiers:
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/verify_v2_confirmatory_runbook_1.py`
   - `python3 scripts/verify_research_v6_spec.py`
   - `python3 scripts/v6_readiness_preflight.py`
   - `python3 scripts/verify_research_v2_selection_authorization_1.py`
3. Confirm expected stable failures (all rc=1).
4. Update handoff (`research_state/agent_handoff.md`) — prepend new entry; also update `.kilo/handoff.md`.
5. Do NOT commit.

## Constraints
- No v1 holdout reuse.
- No evaluation before window completes.
- No candle reads.
- No code changes.

## Initial Task Message for the Next Agent

The prior stewardship cycle is complete. The repository is in a clean, monitored state:

- HEAD `9d608c96b1e6ae573afcd4b644e9f5c32abce3d7` matches origin/main; working tree clean at verification. Drift delta accounted for: prior recorded HEAD `f817b8729e387b51173d7825a0620778359761e4` was stale; corrected to `9d608c96b1e6ae573afcd4b644e9f5c32abce3d7` (intervening commit `9d608c96b` touched only handoff/next-task copies — no source change, verified via `git diff --stat f817b8729..HEAD`).
- All five offline verifiers return rc=1 with stable, documented failures (no new regressions).
- v2 confirmatory window is in progress; earliest end `2027-01-17T22:00:00Z` (~38 days remaining from 2026-12-10T21:11:14Z); evaluation target `2027-01-20T02:00:00Z` (~40 days remaining).
- BRAIN-001: RESOLVED_VERIFIED. No v2 research work authorized.

Your task is to run the next stewardship cycle: verify git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status`), account for any drift delta vs. HEAD `9d608c96b1e6ae573afcd4b644e9f5c32abce3d7`, run the five offline verifiers, confirm the expected stable failures (all rc=1), prepend a new handoff entry to `research_state/agent_handoff.md` (and `.kilo/handoff.md`), and write the initial task message for the following agent. Do not commit — stewardship updates are handoff-only. No evaluation may occur before the confirmatory window completes, and no candles may be read.
" filePath">
/home/runner/work/Quantitative-Breakout-Trading-Strategy-Research-/Quantitative-Breakout-Trading-Strategy-Research-/NEXT_TASK.md