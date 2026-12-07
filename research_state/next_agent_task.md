# Next Agent Task: Stewardship Cycle Verification

## Objective
Perform a routine stewardship cycle to verify repository integrity, confirm v2 confirmatory window status, and record a checkpoint commit.

## Context
- **Current HEAD**: `24ba201fc5c561e93e41187da236f57dc23f4a92` (checkpoint commit)
- **Working tree**: Clean
- **Remote**: Synchronized (`git rev-parse HEAD` == `git ls-remote origin main`)
- **v2 Confirmatory Window**: In progress since `2026-10-19T22:00:00Z`
- **Window Progress**: ~41 days elapsed, ~41 days remaining
- **Earliest End**: `2027-01-17T22:00:00Z` (90 days / 2,160 closed hourly candles)
- **v2 Evaluation**: NOT STARTED (window not complete)
- **No v2 research work authorized** until window ends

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
- Verifier: rc=1 with 4 documented code-hash constraint exceptions (stable, known)
- Acceptance suite: 48/48 passed (rc=0)
- BRAIN-001: RESOLVED_VERIFIED
- Holdout/confirmatory evaluation date-gated until `2027-01-20T02:00:00Z`

### 3. Confirm v2 Confirmatory Window Status
- Window started: `2026-10-19T22:00:00Z`
- Minimum hours: 2,160 (90 days)
- Earliest end: `2027-01-17T22:00:00Z`
- Current progress: ~41 days remaining
- No evaluation permitted before window completes

### 4. Record Checkpoint Commit (if no other changes)
```bash
git commit --allow-empty -m "chore(kilo): checkpoint agent session"
git push
```

### 5. Update Handoff
Append a new "## Latest — TIMESTAMP @ COMMIT_HASH (stewardship cycle complete)" entry to `research_state/agent_handoff.md` with:
- Drift delta (HEAD advancement via checkpoint commit)
- Working tree clean, remote sync confirmed
- v2 confirmatory window status (~days remaining)
- Verifier results (4 documented exceptions)
- Acceptance suite results (48/48 passed)
- BRAIN-001 status
- Authorization state
- Holdout/confirmatory gate status
- Known stable exceptions note

## Authorization Boundary
**DO NOT**:
- Run any v2 confirmatory evaluation (window not complete)
- Fetch confirmatory window data
- Modify any v2 frozen artifacts
- Remediate the 4 documented code-hash exceptions without explicit authorization

## Deliverable
Updated `research_state/agent_handoff.md` with new stewardship cycle entry, and checkpoint commit pushed to origin/main.