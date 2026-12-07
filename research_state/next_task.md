# Next Agent Task — Stewardship Cycle Continuation

**Recorded:** 2026-12-07T10:17:37Z
**Current HEAD:** `50c2ed85891db4677c153539a2673f1a21547418` (drift delta accounted for: prior recorded `73f04c458903aa381bc074b3458290864bd24308` was stale; corrected HEAD matches remote)
**Handoff Reference:** `research_state/agent_handoff.md` (latest entry)

## Current State Summary

- **v2 Confirmatory Window:** IN PROGRESS (started 2026-10-19T22:00:00Z)
- **Window Progress:** ~49 days elapsed, ~41 days remaining
- **Earliest Evaluation Date:** 2027-01-17T22:00:00Z (90 days / 2,160 closed hourly candles)
- **Holdout Evaluation Gate:** 2027-01-20T02:00:00Z (per `scripts/v6_readiness_preflight.py`)
- **All Prerequisites:** COMPLETE & HASH-BOUND (P2, P3, P4, protocol, authorization, runbook, execution path)
- **Acceptance Tests:** 48/48 PASSING
- **Known Exceptions:** 4 documented code-hash constraint exceptions (stable, pre-existing)
- **Working Tree:** CLEAN
- **Remote Sync:** UP TO DATE

## Task for Next Agent

**Objective:** Continue stewardship monitoring cycle

### Immediate Actions (this session)
1. **Verify drift delta:** Confirm `git rev-parse HEAD` == `git ls-remote origin main`; working tree clean
2. **Run verification suite:**
   - `python3 scripts/verify_research_v6_spec.py` (expect rc=1 with 4 documented exceptions)
   - `python3 -m pytest tests/test_v6_confirmatory.py tests/test_v6_readiness_preflight.py -v` (expect 48/48 pass)
   - `python3 scripts/v6_readiness_preflight.py` (confirm evaluation still date-gated)
3. **Record handoff:** Prepend new entry to `research_state/agent_handoff.md` with current timestamp, HEAD, and status
4. **Update next_task.md** (this file) for the subsequent agent

### Authorization Boundary
- **NO v2 research work authorized** until confirmatory window completes (after 2027-01-17T22:00:00Z)
- **NO confirmatory evaluation** until holdout gate opens (after 2027-01-20T02:00:00Z)
- This session is **stewardship only** — verify, record, handoff

### When Window Completes (future session, separate authorization required)
Per `configs/research_v2.json` → `holdout.v2_confirmatory_window` and `configs/research_v2_confirmatory_authorization_1.json`:
1. Fetch confirmatory window data for all 14 in-scope assets (2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z)
2. Run confirmatory evaluation using `src/v2_confirmatory/runner.run_confirmatory`
3. Verify outputs with `scripts/verify_v2_confirmatory_path.py` and `scripts/verify_v2_confirmatory_runbook_1.py`
4. Produce v2 holdout report with all required fields

## Key References
- `configs/research_v2.json` — v2 specification (frozen)
- `configs/research_v2_confirmatory_authorization_1.json` — confirmatory authorization (at most one logical run)
- `configs/research_v2_confirmatory_runbook_1.json` — execution runbook
- `src/v2_confirmatory/` — confirmatory execution path
- `reports/handoff_v2_confirmatory_ready.md` — full confirmatory readiness details