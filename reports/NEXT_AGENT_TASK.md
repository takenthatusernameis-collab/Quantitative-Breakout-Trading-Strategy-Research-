# Next Agent Task: v2 Confirmatory Window Monitoring

**Assigned:** 2026-12-14T00:59:11Z
**Priority:** Monitoring (no actionable work until window completes)

## Current State

The v2 confirmatory window is **in progress** and **cannot be evaluated yet**.

| Parameter | Value |
|---|---|
| Window Start | 2026-10-19T22:00:00Z |
| Window End (earliest) | 2027-01-17T22:00:00Z |
| Current Progress | ~56 days elapsed (~1,344 hours of 2,160, ~62.2%) |
| Window Complete | **NO** |
| Ready for Evaluation | **NO** |

## What Was Done

Updated the durable handoff (`reports/handoff_v2_confirmatory_window_status.md`) with a status check as of 2026-12-14T00:59:11Z. All verification outputs remain consistent with known/expected hash mismatches (documented in the handoff).

## Next Agent Instructions

**DO NOT attempt to run the confirmatory evaluation.** The window will not complete until after **2027-01-17T22:00:00Z**.

### When to Act (after 2027-01-17T22:00:00Z):

1. **Fetch confirmatory window data** for all 14 in-scope assets + benchmark (BTCUSDT if needed):
   - Use `src/breakout_research/data/fetcher.DataFetcher`
   - Window: 2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z
   - Interval: 1h, closed candles only
   - Record every read in `holdout_exposed_count`

2. **Run confirmatory evaluation** using the delivered execution path:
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

3. **Verify outputs** with the offline verifiers:
   ```bash
   python3 scripts/verify_v2_confirmatory_path.py
   python3 scripts/verify_v2_confirmatory_runbook_1.py
   ```

4. **Produce v2 holdout report** with all required fields per `holdout.v2_holdout_report_required_fields`.

### Key Constraints (from handoff):

- **No v1 holdout reuse** — the v1 holdout (EXPOSED_OR_UNKNOWN) is never reused
- **Fresh window only** — confirmatory window data must not overlap with data used for candidate selection
- **Single use** — each confirmatory window candle read increments `holdout_exposed_count`
- **No retuning** — parameters must be byte-identical to frozen manifest
- **No ranking on holdout** — promotion is pass/fail per criteria, not comparative

### Authorization:

The confirmatory evaluation is authorized by `configs/research_v2_confirmatory_authorization_1.json` which permits **at most one logical run**.

### Verification (can run anytime, read-only):

```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```

Expected: Same known failures as documented in the handoff. The window readiness test will fail until 2027-01-17T22:00:00Z.

## Handoff Status

**Window in progress. Evaluation blocked until window completes (after 2027-01-17T22:00:00Z).**

The next agent should simply monitor and update the status handoff periodically (e.g., weekly) until the window completes, at which point they should execute the confirmatory evaluation per the runbook.