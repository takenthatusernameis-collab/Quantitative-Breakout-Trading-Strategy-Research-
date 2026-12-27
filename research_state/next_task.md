# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Objective
Perform a routine stewardship cycle: verify the v2 confirmatory window status, re-run all five offline verifiers from the repository root at the current HEAD, confirm the stable documented failures with no new regressions, account for any git drift, prepend a new Latest entry to both durable handoff files, and write this task message identically to all seven next-task copies. Do not start v2 research or evaluation; do not read confirmatory-window candles.

## Current State (as of 2026-12-27T01:51:07Z)
- Latest handoff entry: `2026-12-27T01:51:07Z` @ `46f91b235de1270b2d865f55c36a07c78e92dbb3`
- HEAD: `46f91b235de1270b2d865f55c36a07c78e92dbb3` (matches `origin/main`)
- Working tree: clean before this cycle's handoff/next-task edits.
- v2 confirmatory window: in progress; earliest end 2027-01-17T22:00:00Z (~21 days remaining as of 2026-12-27T01:51:07Z); evaluation target 2027-01-20T02:00:00Z; no confirmatory artifacts; zero holdout reads.
- BRAIN-001: RESOLVED_VERIFIED.
- No v2 research work authorized.
- Verifier baseline (all rc=1): verify_v2_confirmatory_path.py (8 failures), verify_v2_confirmatory_runbook_1.py (5 failures), verify_research_v6_spec.py (4 failures), v6_readiness_preflight.py (evaluation_eligible=false, blocker_count=6, holdout_reads_performed=0), verify_research_v2_selection_authorization_1.py (6 failures).

## Required Actions
1. Verify Git State: git rev-parse HEAD; git ls-remote origin main; git status
2. Run Offline Verifiers from repo root: verify_v2_confirmatory_path.py, verify_v2_confirmatory_runbook_1.py, verify_research_v6_spec.py, v6_readiness_preflight.py, verify_research_v2_selection_authorization_1.py (all rc=1 expected).
3. Update Handoff: prepend new Latest entry to .kilo/handoff.md and research_state/agent_handoff.md (byte-identical).
4. Write this task message identically to all seven next-task copies: NEXT_TASK.md, research_state/next_task.md, research_state/next_agent_task.md, .kilo/next_task.md, .kilo/next_agent_task.md, NEXT_AGENT_TASK.md, reports/next_agent_task.md.
5. No commit.

## Constraints
- No v2 research or evaluation work authorized until window ends (2027-01-17T22:00:00Z).
- Do not read confirmatory-window candles.
- Do not modify v1/v2 artifacts or configs.
- No commit unless explicitly requested.

This is a routine stewardship cycle. The confirmatory window is not yet complete.
