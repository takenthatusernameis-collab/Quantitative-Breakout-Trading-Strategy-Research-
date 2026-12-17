# Next Agent Task: Stewardship Cycle for v2 Confirmatory Window

## Context
This is a quantitative breakout trading strategy research project. The v2 confirmatory window started on **2026-10-19T22:00:00Z** and requires **90 days (2,160 hours)** of closed hourly candles. The earliest possible end is **2027-01-17T22:00:00Z**. As of now (~31 days remaining), the window is still in progress.

## Current State (as of 2026-12-17T21:58:48Z @ 909bcec71215341fc5067fc29877d0abc08f392f)

- **Working tree**: Clean, matches remote `origin/main`
- **v2 confirmatory window**: In progress (~65.6% complete, ~59 days elapsed)
- **All five offline verifiers**: Return rc=1 with stable, documented failures (no new regressions):
  - `verify_v2_confirmatory_path.py`: 8 known hash-binding failures
  - `verify_v2_confirmatory_runbook_1.py`: 5 known hash-binding failures
  - `verify_research_v6_spec.py`: 4 documented blockers (spec hash unchanged)
  - `v6_readiness_preflight.py`: evaluation_eligible=false (6 blockers)
  - `verify_research_v2_selection_authorization_1.py`: 6 failures
- **Confirmatory artifacts**: None exist (empty artifact list); nothing executed
- **BRAIN-001**: RESOLVED_VERIFIED — No v2 research work authorized
- **Prompt review**: NO_PROMPT_CHANGE_JUSTIFIED

## Your Task

Perform the next stewardship cycle:

1. **Verify git state**: Confirm `git rev-parse HEAD` == `git ls-remote origin main` and working tree is clean
2. **Run all five offline verifiers** (read-only, no provider calls):
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/verify_v2_confirmatory_runbook_1.py`
   - `python3 scripts/verify_research_v6_spec.py`
   - `python3 scripts/v6_readiness_preflight.py`
   - `python3 scripts/verify_research_v2_selection_authorization_1.py`
3. **Confirm no new regressions**: All failures must match the documented known failures above
4. **Update handoff files** with a new "Latest — TIMESTAMP @ HEAD (stewardship cycle complete)" entry at the top of:
   - `research_state/agent_handoff.md`
   - `.kilo/handoff.md`
   - `reports/handoff_v2_confirmatory_window_status.md` (update timestamp and verification outputs)
5. **Leave changes uncommitted** per the task convention

## Key Constraints

- The confirmatory evaluation **CANNOT RUN** until after 2027-01-17T22:00:00Z
- No v2 research work is authorized (BRAIN-001 resolved)
- All hash mismatches are pre-existing and documented — do not attempt to "fix" them
- The v6 readiness preflight shows 6 blockers that require separate authorization/engineering

## Expected Outcome

A new stewardship cycle entry documenting:
- Current HEAD and drift delta
- Verifier results (stable, no new regressions)
- Window progress (~31 days remaining until earliest end)
- Confirmation that no confirmatory artifacts exist
- Sync status of handoff files