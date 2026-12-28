# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Objective
Perform a routine stewardship cycle: verify v2 confirmatory window status, re-run all five offline verifiers from repo root at current HEAD, confirm stable documented failures with no new regressions, account for git drift, prepend a new Latest entry to both durable handoff files, and write this task message identically to all next-task copies. Do not start v2 research/evaluation; do not read confirmatory-window candles.

## Current State (as of 2026-12-28T23:16:07Z)
- HEAD: 333b77cd66a1131472f3db2787f8fb0761c7e5df (matches origin/main).
- v2 confirmatory window in progress; earliest end 2027-01-17T22:00:00Z. No artifacts. BRAIN-001 RESOLVED_VERIFIED. No v2 research authorized.
- Verifier baseline (all rc=1): verify_v2_confirmatory_path.py (8), verify_v2_confirmatory_runbook_1.py (5), verify_research_v6_spec.py (4), v6_readiness_preflight.py (evaluation_eligible=false, blocker_count=6), verify_research_v2_selection_authorization_1.py (6).

## Required Actions
1. Verify git state (rev-parse HEAD, ls-remote, status).
2. Run the five offline verifiers from repo root; expect rc=1 stable failures.
3. Prepend a new Latest entry to both durable handoff files and keep them byte-identical.
4. Write this task message identically to all next-task copies.
5. No commits.

## Constraints
- No v2 research/evaluation until window ends.
- Do not read confirmatory-window candles.
- Do not modify v1/v2 artifacts or configs.
- No commit unless explicitly requested.

**This is a routine stewardship cycle. The confirmatory window is not yet complete.**
