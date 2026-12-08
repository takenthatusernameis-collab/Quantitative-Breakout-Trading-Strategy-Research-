# Next Agent Task: Stewardship Cycle — v2 Confirmatory Window Monitoring

**Trigger:** Scheduled stewardship cycle (no new v2 research work authorized until confirmatory window completes)

## Current State (as of 2026-12-08T07:55:13Z)

- **HEAD:** `6f0f42343d0760ef266ee5e3d7237bc4537be979` (clean, synced with origin/main)
- **v2 Confirmatory Window:** In progress since 2026-10-19T22:00:00Z
  - Earliest end: 2027-01-17T22:00:00Z (~40 days remaining)
  - Evaluation target: 2027-01-20T02:00:00Z
- **Verification Status (all stable, documented exceptions):**
  - `verify_research_v6_spec.py` — rc=1, 4 code-hash exceptions
  - `verify_v2_confirmatory_path.py` — rc=1, known hash mismatches
  - `v6_readiness_preflight.py` — rc=1, `evaluation_eligible=false`
  - `verify_research_v2_selection_authorization_1.py` — rc=1, authorized value retained
  - `BRAIN-001` — RESOLVED_VERIFIED
- **Authorization:** No v2 research work authorized until window ends

## Required Actions for Next Cycle

1. **Verify git sync:** Confirm `git rev-parse HEAD` == `git ls-remote origin main`; working tree clean
2. **Run verification scripts** (read-only, no provider calls):
   - `python3 scripts/verify_research_v6_spec.py`
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/v6_readiness_preflight.py`
   - `python3 scripts/verify_research_v2_selection_authorization_1.py`
3. **Confirm status unchanged:** All exceptions stable, no new drift, no unauthorized work
4. **Update `research_state/agent_handoff.md`** with new "Latest —" entry:
   - Timestamp (ISO 8601 UTC)
   - Current HEAD
   - Drift delta status
   - v2 confirmatory window progress
   - Verification script results
   - BRAIN-001 status
   - Authorization statement
5. **Do not commit** unless drift correction requires a benign checkpoint commit

## Next Evaluation Window

The v2 confirmatory evaluation may proceed **only after 2027-01-17T22:00:00Z** (90-day window complete), per:
- `configs/research_v2.json` → `holdout.v2_confirmatory_window`
- `configs/research_v2_confirmatory_authorization_1.json` (single logical run authorized)
- `configs/research_v2_confirmatory_runbook_1.json` (execution procedure)

Until then: stewardship cycles only. No data reads, no execution, no manifest modifications.

## Handoff Reference

See `reports/handoff_v2_confirmatory_ready.md` for full evaluation procedure when window completes.