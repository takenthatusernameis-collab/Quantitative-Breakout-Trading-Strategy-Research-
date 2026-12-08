# Next Agent Task: Stewardship Cycle

## Context

The v2 confirmatory window is **in progress** and will not complete until **2027-01-17T22:00:00Z** (approximately 40 days remaining). No v2 research work is authorized during this window.

## Current State (as of 2026-12-08T19:00:38Z)

- **HEAD:** `e07067f634e4da4ebf390e01109d06d5780b1381` (matches remote, working tree clean)
- **v2 confirmatory window:** Started 2026-10-19T22:00:00Z, ends 2027-01-17T22:00:00Z (~50 days elapsed, ~40 days remaining)
- **Evaluation target:** 2027-01-20T02:00:00Z
- **BRAIN-001:** RESOLVED_VERIFIED

## Verification Status (all stable, expected failures documented)

| Script | Status | Notes |
|--------|--------|-------|
| `verify_research_v6_spec.py` | rc=1 | 4 documented code-hash exceptions |
| `verify_v2_confirmatory_path.py` | rc=1 | Known hash mismatches (source tree digest, v1 artifact, universe manifest) |
| `v6_readiness_preflight.py` | rc=1 | `evaluation_eligible=false` |
| `verify_research_v2_selection_authorization_1.py` | rc=1 | Authorized value of record retained |
| `verify_v2_confirmatory_runbook_1.py` | rc=1 | Known hash mismatches |

## Task

Perform a **stewardship cycle**:

1. **Verify drift:** Confirm `git rev-parse HEAD` == `git ls-remote origin main` and working tree is clean
2. **Run all verification scripts** (listed above) and confirm failures match documented expectations
3. **Update `research_state/agent_handoff.md`** with a new "Latest" entry at the top recording:
   - Current timestamp and HEAD
   - Drift delta (if any)
   - Verification results
   - Confirmation that no v2 research work is authorized
4. **Do NOT make any commits** unless drift correction via benign checkpoint is needed

## Constraints

- The v2 confirmatory window **cannot be evaluated** until after 2027-01-17T22:00:00Z
- No v1 holdout data reuse permitted
- All v2 artifacts are frozen and hash-bound
- No retuning, no ranking on holdout, single-use window

## Next Evaluation Window

When the confirmatory window completes (after 2027-01-17T22:00:00Z), the next authorized session will:
1. Fetch confirmatory window data for all 14 in-scope assets
2. Run `v2_confirmatory.runner.run_confirmatory`
3. Verify outputs with `verify_v2_confirmatory_path.py` and `verify_v2_confirmatory_runbook_1.py`
4. Produce v2 holdout report per `holdout.v2_holdout_report_required_fields`

## Handoff Reference

See `reports/handoff_v2_confirmatory_ready.md` for full evaluation procedure and `reports/handoff_v2_confirmatory_window_status.md` for current window status.