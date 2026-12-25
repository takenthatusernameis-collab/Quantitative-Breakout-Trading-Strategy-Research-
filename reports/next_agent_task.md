# Next Agent Initial Task

**Objective:** Monitor the v2 confirmatory window and, once it completes (after 2027-01-17T22:00:00Z), execute the single authorized confirmatory evaluation run.

## Current State
- Window: 2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z
- As of 2026-12-25: ~67 days elapsed (~74%). Window NOT complete.
- 14 in-scope assets frozen. Evaluation authorized: at most one logical run.
- Verifiers report known/expected hash mismatches only.

## Immediate Actions (while window open)
1. Do NOT run confirmatory evaluation.
2. Re-run verifiers periodically to confirm no new regressions:
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/verify_v2_confirmatory_runbook_1.py`
3. Track elapsed hours against 2,160 minimum.

## When window completes (after 2027-01-17T22:00:00Z)
1. Fetch confirmatory window data for all 14 in-scope assets via `DataFetcher` (1h, closed candles only); record every read in `holdout_exposed_count`.
2. Run:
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
3. Verify outputs with both offline verifiers.
4. Produce v2 holdout report per `holdout.v2_holdout_report_required_fields`.

## Constraints
- No v1 holdout reuse; fresh window only; single use; no retuning; no ranking on holdout.
- Parameters byte-identical to frozen manifest.
- Run writes only to v2 confirmatory paths.

## References
- Handoff: `reports/handoff_v2_window_status_2026-12-25.md`
- Authorization: `configs/research_v2_confirmatory_authorization_1.json`
- Runbook: `configs/research_v2_confirmatory_runbook_1.json`
