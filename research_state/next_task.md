# Next Agent Task — Stewardship Cycle Continuation

## Context
- **Current HEAD:** `9368d801d8c3f22cb4f59ac5516189c0bf66b40b` (matches remote; working tree clean)
- **v2 Confirmatory Window:** In progress since 2026-10-19T22:00:00Z
- **Earliest Window End:** 2027-01-17T22:00:00Z (~40 days remaining)
- **Evaluation Target:** 2027-01-20T02:00:00Z
- **Authorization:** `configs/research_v2_confirmatory_authorization_1.json` permits at most one logical run

## Verification Status (All Stable/Known)
| Script | Status | Notes |
|--------|--------|-------|
| `verify_research_v6_spec.py` | rc=1 | 4 documented code-hash exceptions (stable) |
| `verify_v2_confirmatory_path.py` | rc=1 | Known hash mismatches (checkout enumeration order, candidate/universe manifest drift) |
| `v6_readiness_preflight.py` | rc=1 | `evaluation_eligible=false` (confirmatory runner absent, pagination clarification needed, confirmatory authorization not published, benchmark not published) |
| `verify_research_v2_selection_authorization_1.py` | rc=1 | Authorized value of record retained (stable) |
| `verify_v2_confirmatory_runbook_1.py` | rc=1 | Known hash mismatches (same as path verification) |

## Key Constraints
- **No v2 research work authorized** — the confirmatory evaluation CANNOT RUN until after 2027-01-17T22:00:00Z
- **BRAIN-001:** RESOLVED_VERIFIED
- Working tree is clean; no new commits should be made during stewardship cycles

## Required Actions for Next Cycle
1. **Drift check:** `git rev-parse HEAD` vs `git ls-remote origin main` — record any delta
2. **Run verification suite** (read-only, no provider calls):
   - `python3 scripts/verify_research_v6_spec.py`
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/v6_readiness_preflight.py`
   - `python3 scripts/verify_research_v2_selection_authorization_1.py`
   - `python3 scripts/verify_v2_confirmatory_runbook_1.py`
3. **Update handoff:** Prepend new entry to `research_state/agent_handoff.md` with:
   - Timestamp (UTC ISO-8601)
   - Current HEAD
   - Drift delta status
   - Window progress (~days elapsed / ~40 days remaining)
   - Verification results (all rc=1 with documented exceptions)
   - Confirmation that no v2 research work is authorized
4. **Update next_task.md** for the following agent

## When Window Completes (After 2027-01-17T22:00:00Z)
The confirmatory evaluation can proceed per `reports/handoff_v2_confirmatory_window_status.md`:
1. Fetch confirmatory window data (2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z, 1h closed candles)
2. Run confirmatory evaluation via `v2_confirmatory.runner.run_confirmatory`
3. Verify outputs with offline verifiers
4. Produce v2 holdout report

## Files to Reference
- `research_state/agent_handoff.md` — full history
- `reports/handoff_v2_confirmatory_window_status.md` — window status and runbook
- `reports/handoff_v2_confirmatory_ready.md` — original confirmatory ready handoff
- `configs/research_v2_confirmatory_authorization_1.json` — authorization (single logical run)

---
**Do not commit.** Stewardship cycles are checkpoint-only; no code changes required.