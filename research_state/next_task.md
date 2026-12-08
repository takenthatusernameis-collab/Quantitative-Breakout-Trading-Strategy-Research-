# Next Agent Task: v2 Confirmatory Window Stewardship Cycle

**Recorded:** 2026-12-08T05:13:15Z
**Current HEAD:** `ba34b6a0ddf519567f35fdc090c9955d907d4821` (matches remote)
**Prior Recorded HEAD:** `2c4ca8badac0fe529df394a81faf0711536d7963` (stale, corrected in this cycle)

## Objective

Run the v2 confirmatory window stewardship cycle: verify drift, run read-only verification scripts, record state in the durable handoff. No code changes, no commits unless explicitly authorized.

## Current State

- **v2 confirmatory window:** IN PROGRESS
  - Window opened: 2026-10-19T22:00:00Z
  - Minimum duration: 2,160 hours (90 days)
  - Earliest possible end: **2027-01-17T22:00:00Z** (~40 days remaining)
  - Evaluation target: **2027-01-20T02:00:00Z**
  - Single-use window: YES (v1 holdout overlap forbidden, selection data reuse excluded)

- **Authorization status:** NO v2 RESEARCH WORK AUTHORIZED
  - Confirmatory evaluation requires separate recorded decision + evidence per `authorization.unblocking_condition`
  - Current cycle is read-only monitoring only

- **Verification scripts (all rc=1, known stable exceptions):**
  - `verify_research_v6_spec.py`: 4 documented code-hash exceptions
  - `verify_v2_confirmatory_path.py`: known hash mismatches (source tree digest, v1 artifact)
  - `verify_v2_confirmatory_runbook_1.py`: known hash mismatches
  - `v6_readiness_preflight.py`: evaluation_eligible=false (window not complete)
  - `verify_research_v2_selection_authorization_1.py`: authorized value of record retained

- **BRAIN-001:** RESOLVED_VERIFIED

## Required Actions for Next Cycle

1. **Check drift:** `git rev-parse HEAD` vs `git ls-remote origin main` vs prior recorded HEAD in `agent_handoff.md`
2. **Run verification scripts** (read-only, no provider calls):
   ```bash
   python3 scripts/verify_research_v6_spec.py
   python3 scripts/verify_v2_confirmatory_path.py
   python3 scripts/verify_v2_confirmatory_runbook_1.py
   python3 scripts/v6_readiness_preflight.py
   python3 scripts/verify_research_v2_selection_authorization_1.py
   ```
3. **Record new handoff entry** at top of `research_state/agent_handoff.md` with:
   - Timestamp (ISO 8601 UTC)
   - Current HEAD
   - Drift delta (if any)
   - Verification script results
   - v2 confirmatory window status
   - Authorization status
4. **Update `research_state/next_task.md`** for the following agent

## Do NOT Do

- ❌ Modify any code or configuration
- ❌ Create commits (unless explicitly authorized for a specific research step)
- ❌ Run any data fetches or backtests (confirmatory window not complete)
- ❌ Attempt to remediate known stable hash mismatches without explicit authorization

## When the Window Completes (after 2027-01-17T22:00:00Z)

A separate authorized session will:
1. Fetch confirmatory window data for 14 in-scope assets
2. Run confirmatory evaluation via `src/v2_confirmatory/runner.run_confirmatory`
3. Verify outputs with `verify_v2_confirmatory_path.py` and `verify_v2_confirmatory_runbook_1.py`
4. Produce v2 holdout report per `holdout.v2_holdout_report_required_fields`

## Handoff Reference

- `research_state/agent_handoff.md` — durable handoff log (prepend entries)
- `reports/handoff_v2_confirmatory_ready.md` — detailed confirmatory window spec
- `configs/research_v2.json` — preregistered v2 specification
- `configs/research_v2_confirmatory_authorization_1.json` — confirmatory evaluation authorization

---

**This task is complete.** Next agent should execute the stewardship cycle above.