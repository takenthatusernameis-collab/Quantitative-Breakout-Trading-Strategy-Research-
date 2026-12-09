# Next Agent Task: v2 Confirmatory Window Stewardship

**Context:** The v2 confirmatory window is in progress (started 2026-10-19T22:00:00Z, ends 2027-01-17T22:00:00Z). Currently ~51 days elapsed, ~39 days remaining. No evaluation can run until after the window completes.

## Immediate Task (Stewardship Cycle)

1. **Verify git sync**: `git rev-parse HEAD` == `git ls-remote origin main`
2. **Run offline verifiers** (read-only, no provider calls):
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/verify_v2_confirmatory_runbook_1.py`
   - `python3 scripts/verify_research_v6_spec.py`
   - `python3 scripts/v6_readiness_preflight.py`
   - `python3 scripts/verify_research_v2_selection_authorization_1.py`
3. **Confirm status**: All verifiers show known/stable failures (documented hash mismatches, v6 not ready, etc.)
4. **Update handoff**: Add new entry to `research_state/agent_handoff.md` with current timestamp, HEAD, and status
5. **No commits**: Working tree should remain clean; no new commit made

## Expected Verifier Results

- `verify_v2_confirmatory_path.py`: ok=false, known hash mismatches (source tree digest drift, candidate_manifest_v2.json, universe_manifest_v2.json, v1 campaign code hash)
- `verify_v2_confirmatory_runbook_1.py`: ok=false, same known mismatches
- `verify_research_v6_spec.py`: ok=false, 4 documented code-hash exceptions
- `v6_readiness_preflight.py`: evaluation_eligible=false, blocker_count=6
- `verify_research_v2_selection_authorization_1.py`: ok=false, authorized value of record retained

## Critical Constraint

**The confirmatory evaluation CANNOT RUN until after 2027-01-17T22:00:00Z.** The 90-day (2,160 hour) window requires 2,160 closed hourly candles.

## Future Task (After Window Completes)

When the window completes (after 2027-01-17T22:00:00Z), a separate authorized session must:

1. Fetch confirmatory window data for all 14 in-scope assets + benchmark (BTCUSDT):
   - Use `src/breakout_research/data/fetcher.DataFetcher`
   - Window: 2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z
   - Interval: 1h, closed candles only
   - Record every read in `holdout_exposed_count`

2. Run confirmatory evaluation using the delivered execution path:
   ```python
   from v2_confirmatory.runner import run_confirmatory, default_workspace
   from v2_confirmatory.data import retrieve_window_candles
   from breakout_research.data.fetcher import DataFetcher

   workspace = default_workspace(Path("."))
   fetcher = DataFetcher()

   def fetch_rows(symbol, start_ms, end_ms):
       return fetcher.fetch_klines(symbol, "1h", start_time=start_ms, end_time=end_ms)

   report = run_confirmatory(workspace, fetch_rows=fetch_rows)
   ```

3. Verify outputs with offline verifiers
4. Produce v2 holdout report with all required fields per `holdout.v2_holdout_report_required_fields`

## Key Constraints Reminder

- No v1 holdout reuse — the v1 holdout (EXPOSED_OR_UNKNOWN) is never reused
- Fresh window only — confirmatory window data must not overlap with data used for candidate selection
- Single use — each confirmatory window candle read increments holdout_exposed_count
- No retuning — parameters must be byte-identical to frozen manifest
- No ranking on holdout — promotion is pass/fail per criteria, not comparative

## Authorization

- Current session: Stewardship only (no research work authorized)
- Confirmatory evaluation requires separate recorded decision and evidence per `authorization.unblocking_condition`
- v6 is not yet ready for evaluation (6 blockers)

---

**Handoff Reference:** `research_state/agent_handoff.md` (latest entry: 2026-12-09T14:06:38Z @ c2344620f4cefc9039a74b72f02dcc9ca9246348)
**Window Status:** `reports/handoff_v2_confirmatory_window_status.md`
**Candidate Freeze:** `reports/handoff_v2_candidate_freeze_complete.md`