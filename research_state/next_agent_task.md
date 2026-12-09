# Next Agent Task — v2 Confirmatory Window Stewardship

**Recorded:** 2026-12-09T02:43:39Z
**Current HEAD:** `3fb6bcd0d2278c62c029aa44d08b5a3b8dee85df` (matches remote; working tree clean)

## Current State

The v2 confirmatory window is **in progress** and **not yet eligible for evaluation**.

| Parameter | Value |
|---|---|
| Window Start | 2026-10-19T22:00:00Z |
| Minimum Hours Required | 2,160 (90 days) |
| Earliest Possible End | 2027-01-17T22:00:00Z |
| Current Progress | ~51 days elapsed (~56.7% of window) |
| Evaluation Target | 2027-01-20T02:00:00Z (~40 days remaining) |
| Window Complete | **NO** |
| Ready for Evaluation | **NO** |

## Verification Status (All Stable/Known)

- `verify_research_v6_spec.py`: rc=1 — 4 documented code-hash exceptions (stable)
- `verify_v2_confirmatory_path.py`: rc=1 — known hash mismatches (stable, documented in handoff_v2_confirmatory_ready.md)
- `v6_readiness_preflight.py`: rc=1 — evaluation_eligible=false
- `verify_research_v2_selection_authorization_1.py`: rc=1 — authorized value of record retained (stable)
- `verify_v2_confirmatory_runbook_1.py`: rc=1 — known hash mismatches (stable)
- BRAIN-001: RESOLVED_VERIFIED

## Task for Next Agent

**This is a stewardship/monitoring cycle. No research work is authorized.**

1. **Verify drift delta**: Confirm `git rev-parse HEAD` == `git ls-remote origin main` and working tree is clean.
2. **Re-run all verification scripts** (read-only, no provider calls):
   - `python3 scripts/verify_research_v6_spec.py`
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/v6_readiness_preflight.py`
   - `python3 scripts/verify_research_v2_selection_authorization_1.py`
   - `python3 scripts/verify_v2_confirmatory_runbook_1.py`
3. **Confirm all failures match documented known issues** (no new regressions).
4. **Update handoff**: Prepend a new entry to `research_state/agent_handoff.md` and `.kilo/handoff.md` with current timestamp, HEAD, and verification results.
5. **Update next task**: Write a fresh `research_state/next_agent_task.md`, `research_state/next_task.md`, `.kilo/next_agent_task.md`, and `.kilo/next_task.md` for the following agent.
6. **Do not commit** — this is a monitoring cycle; no code changes.

## Key Constraints

- **No v2 research work authorized** — the confirmatory window has not completed (90 days not elapsed).
- **No v1 holdout reuse** — the v1 holdout (EXPOSED_OR_UNKNOWN) is never reused.
- **Fresh window only** — confirmatory data must not overlap with candidate selection data.
- **Single logical run** — authorization permits at most one confirmatory evaluation.

## When Window Completes (after 2027-01-17T22:00:00Z)

The next authorized session will:
1. Fetch confirmatory window data for 14 in-scope assets (2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z, 1h closed candles)
2. Run confirmatory evaluation via `v2_confirmatory.runner.run_confirmatory`
3. Verify outputs with offline verifiers
4. Produce v2 holdout report per `holdout.v2_holdout_report_required_fields`

---

**Handoff Reference:** `reports/handoff_v2_confirmatory_window_status.md` (detailed window status)
**Full History:** `research_state/agent_handoff.md`
