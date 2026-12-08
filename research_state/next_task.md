# Next Agent Task: Stewardship Cycle Verification

## Context
The v2 confirmatory window is in progress (90-day window from **2026-10-19T22:00:00Z** to **2027-01-17T22:00:00Z**). Evaluation target: **2027-01-20T02:00:00Z**.

All v2 prerequisites are complete and hash-bound. The confirmatory window requires no action until it completes (~41 days remaining as of 2026-12-08).

## Task
Run the stewardship cycle verification to confirm:
1. Repository state is clean and synced with remote
2. All verification scripts produce expected stable results
3. No unauthorized changes have been made
4. Update the handoff with current HEAD and timestamp

## Commands to Run
```bash
# Verify repository state
git status
git rev-parse HEAD
git ls-remote origin main

# Run verification scripts (all expected to exit rc=1 with documented stable exceptions)
python3 scripts/verify_research_v6_spec.py
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/v6_readiness_preflight.py
python3 scripts/verify_research_v2_selection_authorization_1.py
```

## Expected Results
- `verify_research_v6_spec.py`: rc=1, 4 documented code-hash exceptions (stable)
- `verify_v2_confirmatory_path.py`: rc=1, known hash mismatches (stable)
- `v6_readiness_preflight.py`: rc=1, `evaluation_eligible=false`
- `verify_research_v2_selection_authorization_1.py`: rc=1, authorized value of record retained
- BRAIN-001: RESOLVED_VERIFIED
- Working tree clean, HEAD matches remote

## Deliverable
Update `research_state/agent_handoff.md` with a new entry at the top containing:
- Timestamp (ISO 8601 UTC)
- Current HEAD commit hash
- Drift delta status
- v2 confirmatory window status
- Verification script results
- BRAIN-001 status
- Authorization statement: "No v2 research work authorized"

## Constraints
- **No v2 research work authorized** until confirmatory window completes
- **No commits** unless explicitly required
- This is a read-only verification cycle