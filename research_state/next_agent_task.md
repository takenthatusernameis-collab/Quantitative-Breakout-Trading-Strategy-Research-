# Next Agent Task: Stewardship Cycle Continuation

**Recorded:** 2026-12-07T19:06:10Z
**Current HEAD:** `8c4b9e21446a02f2d329a685eaca5536564fe5ef`
**Project State:** v2 confirmatory window in progress

## Objective

Perform a stewardship cycle to verify project integrity and update the durable handoff. No v2 research work is authorized until the confirmatory window completes.

## Current State Summary

| Parameter | Value |
|-----------|-------|
| v2 Confirmatory Window Start | 2026-10-19T22:00:00Z |
| Minimum Duration | 2,160 hours (90 days) |
| Earliest Possible End | 2027-01-17T22:00:00Z |
| Days Elapsed | ~49 |
| Days Remaining | ~41 |
| v2 Evaluation Status | NOT STARTED (window not complete) |
| Authorization | Intact (authorized: true) |

## Verification Results (All Stable/Known)

- **verify_research_v6_spec.py**: rc=1, 4 documented code-hash constraint exceptions (stable)
- **verify_v2_confirmatory_path.py**: rc=1, known hash mismatches (stable, documented)
- **verify_v2_confirmatory_protocol.py**: rc=1, known hash mismatches (stable, documented)
- **verify_v2_confirmatory_runbook_1.py**: rc=1, known hash mismatches (stable, documented)
- **v6_readiness_preflight.py**: evaluation_eligible=false, target 2027-01-20T02:00:00Z
- **BRAIN-001**: RESOLVED_VERIFIED
- **Git**: Working tree clean, HEAD == remote HEAD
- **Acceptance suite**: Not run (pytest unavailable in this environment)

## Known Exceptions (Stable, Not Remediated Without Authorization)

1. Source tree canonical digest mismatch: recorded `3e8e4169...` vs recomputed `8cd17522...` (checkout enumeration order drift)
2. Pre-existing v1 artifact hash mismatch: `research/candidate_manifest_v2.json`
3. v1 campaign authorization code hash changed
4. Various frozen artifacts not matching recorded hashes (documented in verification outputs)

## Required Actions

1. **Run all verification scripts** to confirm state unchanged:
   - `python3 scripts/verify_research_v6_spec.py`
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/verify_v2_confirmatory_protocol.py`
   - `python3 scripts/verify_v2_confirmatory_runbook_1.py`
   - `python3 scripts/v6_readiness_preflight.py`

2. **Verify git state**:
   - `git status` (should be clean)
   - `git rev-parse HEAD` == `git ls-remote origin main`

3. **Update agent_handoff.md** with new "Latest — [timestamp] @ [HEAD] (stewardship cycle complete)" entry

4. **Update next_agent_task.md** for the subsequent agent

## Authorization Boundaries

- **NO v2 research work authorized** until confirmatory window completes (after 2027-01-17T22:00:00Z)
- **NO confirmatory evaluation** until window complete AND separate explicit authorization obtained
- **NO modification** of v1 artifacts or v2 frozen artifacts
- Stewardship cycles are read-only verification only

## Next Evaluation Window

The v2 confirmatory evaluation may proceed **only after**:
1. 90-day window completes (2027-01-17T22:00:00Z)
2. Fresh, unexposed 2,160 hourly candles available for all 14 in-scope assets
3. Separate explicit confirmatory authorization published per `configs/research_v2_confirmatory_authorization_1.json`
4. All engineering prerequisites resolved (confirmatory runner, scope contract, retrieval contract, benchmark series)

## Handoff Protocol

- Append new entry to `research_state/agent_handoff.md` (prepend to top)
- Update this `next_agent_task.md` with current timestamp and state
- No commits required unless explicitly authorized
- All verification must be read-only (no provider calls, no data mutation)