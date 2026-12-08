# Next Agent Task: Stewardship Cycle

**Recorded:** 2026-12-08T07:25:24Z
**Current HEAD:** `4aa121eb881d3ea2c7ad3f86fed93c9ecab91b2d` (matches remote main)
**Working Tree:** Clean

## Current State Summary

- **v2 Confirmatory Window:** In progress since 2026-10-19T22:00:00Z
  - Earliest possible end: **2027-01-17T22:00:00Z** (~40 days remaining)
  - Evaluation target: **2027-01-20T02:00:00Z**
  - No evaluation started (window not complete)

- **Verification Status (all stable, known exceptions):**
  - `verify_research_v6_spec.py`: rc=1 — 4 documented code-hash constraint exceptions
  - `verify_v2_confirmatory_path.py`: rc=1 — known hash mismatches (source tree digest, v1/v2 artifact hashes)
  - `v6_readiness_preflight.py`: rc=1 — `evaluation_eligible=false` (engineering/data prerequisites not met)
  - `verify_research_v2_selection_authorization_1.py`: rc=1 — authorized value of record retained

- **BRAIN-001:** RESOLVED_VERIFIED

- **Authorization:** No v2 research work authorized until confirmatory window completes. The confirmatory evaluation requires separate explicit authorization per `configs/research_v2_confirmatory_authorization_1.json`.

## Task for Next Agent

Perform the next **stewardship cycle** (periodic maintenance check):

1. **Check drift:** Run `git rev-parse HEAD` and `git ls-remote origin main` to verify HEAD matches remote.
2. **Run verifiers** (read-only, no provider calls):
   - `python3 scripts/verify_research_v6_spec.py`
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/v6_readiness_preflight.py`
   - `python3 scripts/verify_research_v2_selection_authorization_1.py`
3. **Confirm status:** v2 confirmatory window progress, BRAIN-001 status, authorization state.
4. **Update handoff:** Prepend a new entry to `research_state/agent_handoff.md` following the established format:
   - Timestamp in ISO 8601 UTC
   - Current HEAD
   - Drift delta (if any)
   - Verifier results (rc and exception summary)
   - Window status
   - Authorization statement
5. **Update next_task.md:** Write a fresh task message for the subsequent agent.

## Important Constraints

- **Do not make any commits** — handoff/next-task updates are recorded in files only.
- **Do not run any research work** — v2 confirmatory evaluation is date-gated and requires separate authorization.
- **Read-only verification only** — all verifiers must run without provider calls or state changes.
- **Known exceptions are stable** — do not attempt to remediate without explicit authorization.

## Next Evaluation Window

The v2 confirmatory evaluation may proceed **only after 2027-01-17T22:00:00Z** (90-day window complete), with evaluation target **2027-01-20T02:00:00Z**. At that time, a separately authorized session must:
1. Fetch confirmatory window data (2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z)
2. Run confirmatory evaluation via `src/v2_confirmatory/runner.run_confirmatory`
3. Verify outputs with `verify_v2_confirmatory_path.py` and `verify_v2_confirmatory_runbook_1.py`
4. Produce v2 holdout report per `holdout.v2_holdout_report_required_fields`

---
*This task message is for the next stewardship cycle agent. Update `research_state/next_task.md` upon completion.*
