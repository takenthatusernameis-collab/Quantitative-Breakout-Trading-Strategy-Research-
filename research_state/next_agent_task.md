# Next Agent Task: Stewardship Cycle Continuation

## Objective
Run the periodic stewardship cycle verification to confirm system integrity, update the durable handoff, and maintain authorization state. No code changes and no v2 research work are authorized in this session.

## Current State (as of 2026-12-07T18:33:47Z)
- **HEAD**: `2af6339f3850aa19785fcf3648a2b2264d0c7459` (clean working tree, remote synchronized, no commit made). Drift delta accounted for: HEAD advanced `9d2e898948f09a49a4fb2abf6da2d9059106dd37` -> `2af6339f3850aa19785fcf3648a2b2264d0c7459` via benign checkpoint commit.
- **Working tree**: Clean
- **Remote**: Synchronized (`git rev-parse HEAD` == `git ls-remote origin main`)
- **Last verified state**: verifier rc=1 with the 4 stable documented code-hash exceptions; acceptance suite not run (pytest unavailable in this environment); readiness preflight rc=1 with evaluation_eligible:false; BRAIN-001 RESOLVED_VERIFIED (`research/data_manifest.json` provenance_ok:true, data_min_history_ok:true); authorization intact (`research_state/campaign_authorization.json` authorized:true; manifest_hash `7031ee6264e7d2df2190588c82f9b2eac059a0d2b73dbe70da0d89eef71ffe8d` recomputed == recorded)
- **v2 Confirmatory Window**: In progress since `2026-10-19T22:00:00Z`
- **Window Progress**: ~41 days remaining
- **Earliest End**: `2027-01-17T22:00:00Z` (90 days / 2,160 closed hourly candles)
- **v2 Evaluation**: NOT STARTED (window not complete); `research/holdout_campaign_result.json` absent
- **No v2 research work authorized** until the window ends

## Required Actions

### 1. Verify Repository State
```bash
git status
git rev-parse HEAD
git ls-remote origin main
```
Confirm: working tree clean, HEAD matches remote.

### 2. Run Verification Suite
```bash
python3 scripts/verify_research_v6_spec.py
python3 scripts/v6_readiness_preflight.py
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v6_selection_authorization_1.py
python3 -m pytest tests/test_v6_confirmatory.py tests/test_v6_readiness_preflight.py -v
```
Expected:
- Verifier: rc=1 with the 4 documented code-hash constraint exceptions (stable, known; do NOT remediate without authorization)
- Readiness preflight: evaluation_eligible:false, evaluation target `2027-01-20T02:00:00Z`
- Acceptance suite: 48/48 passed (rc=0) — note pytest unavailable in this environment

### 3. Confirm v2 Confirmatory Window Status
- Window started: `2026-10-19T22:00:00Z`
- Minimum hours: 2,160 (90 days)
- Earliest end: `2027-01-17T22:00:00Z`
- No evaluation permitted before the window completes

### 4. Update Handoff
Append a new "## Latest — TIMESTAMP @ COMMIT_HASH (stewardship cycle complete)" entry to `.kilo/handoff.md` and `research_state/agent_handoff.md` (byte-identical pairs), recording the cycle result. Update the HEAD reference in `.kilo/next_task.md` and `research_state/next_task.md`. Do not commit unless authorized.

## Authorization Boundary
**DO NOT**:
- Run any v2 confirmatory evaluation (window not complete)
- Fetch confirmatory window data
- Modify any v2 frozen artifacts
- Remediate the 4 documented code-hash exceptions without explicit authorization

## Deliverable
Updated `.kilo/handoff.md` and `research_state/agent_handoff.md` with a new stewardship cycle entry. No new commit unless authorized.
