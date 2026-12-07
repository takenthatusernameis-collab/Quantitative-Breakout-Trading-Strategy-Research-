# Next Agent Task: Stewardship Cycle Verification

## Objective
Perform a routine stewardship cycle to verify repository integrity, confirm the v2 confirmatory window status, and record a checkpoint commit.

## Context
- **Current HEAD**: `708c9672706a24f033a89edb843ed776020761c9` (checkpoint commit, pushed to origin/main)
- **Working tree**: Clean
- **Remote**: Synchronized (`git rev-parse HEAD` == `git ls-remote origin main`)
- **Last verified state**: verifier rc=1 with the 4 stable documented code-hash exceptions; acceptance suite 48/48 (rc=0); BRAIN-001 RESOLVED_VERIFIED (`research/data_manifest.json` provenance_ok:true, data_min_history_ok:true); authorization intact (`research_state/campaign_authorization.json` authorized:true)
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
python3 -m pytest tests/test_v6_confirmatory.py tests/test_v6_readiness_preflight.py -v
```
Expected:
- Verifier: rc=1 with the 4 documented code-hash constraint exceptions (stable, known; do NOT remediate without authorization)
- Acceptance suite: 48/48 passed (rc=0)
- BRAIN-001: RESOLVED_VERIFIED
- Holdout/confirmatory evaluation date-gated until `2027-01-20T02:00:00Z`

### 3. Confirm v2 Confirmatory Window Status
- Window started: `2026-10-19T22:00:00Z`
- Minimum hours: 2,160 (90 days)
- Earliest end: `2027-01-17T22:00:00Z`
- No evaluation permitted before the window completes

### 4. Record Checkpoint Commit (if no other changes)
```bash
git commit --allow-empty -m "chore(kilo): checkpoint agent session"
git push
```

### 5. Update Handoff
Append a new "## Latest — TIMESTAMP @ COMMIT_HASH (stewardship cycle complete)" entry to `research_state/agent_handoff.md` and `.kilo/handoff.md` (byte-identical pairs), recording the cycle result. Update the HEAD reference in `.kilo/next_task.md`. Do not commit unless authorized.

## Authorization Boundary
**DO NOT**:
- Run any v2 confirmatory evaluation (window not complete)
- Fetch confirmatory window data
- Modify any v2 frozen artifacts
- Remediate the 4 documented code-hash exceptions without explicit authorization

## Deliverable
Updated `research_state/agent_handoff.md` and `.kilo/handoff.md` with a new stewardship cycle entry, and a checkpoint commit pushed to origin/main.
