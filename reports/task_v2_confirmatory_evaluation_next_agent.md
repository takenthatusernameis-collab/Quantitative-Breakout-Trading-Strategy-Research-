# Task for Next Agent: Execute v2 Confirmatory Window Evaluation

## Objective
Run the single authorized v2 confirmatory evaluation of the 14 selected configurations on the fresh 90-day confirmatory window, and produce the v2 holdout report.

## Prerequisites (Already Delivered and Frozen)
- All v2 artifacts frozen and hash-bound (see `reports/handoff_v2_confirmatory_ready.md`)
- 14 selected configurations in `research/v2_selected_configurations_manifest.json`
- Confirmatory protocol, amendment, authorization, and runbook frozen
- Execution path `src/v2_confirmatory/` delivered and verified

## Window Status (as of 2026-12-09T03:25:22Z)
- **Window opens:** 2026-10-19T22:00:00Z
- **Minimum duration:** 2,160 hours (90 days)
- **Earliest end:** 2027-01-17T22:00:00Z
- **Current progress:** ~51 days elapsed (~1,224 hours of 2,160, ~56.7%)
- **Window complete:** NO
- **Ready for evaluation:** NO

## Action Required
**WAIT until after 2027-01-17T22:00:00Z** (when the window has 2,160 closed hourly candles), then execute the evaluation.

## Execution Steps (When Window Completes)

### 1. Verify Window Readiness
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```
Confirm `earliest_possible_end_utc` has passed and window holds ≥2,160 closed hourly candles.

### 2. Fetch Confirmatory Window Data
For each of the 14 in-scope assets, fetch hourly candles from Binance for the window period:
```
Start: 2026-10-19T22:00:00Z (1792485600000 ms)
End:   2027-01-17T22:00:00Z (1800252000000 ms)
```
Use `src/breakout_research/data/fetcher.DataFetcher` with failover endpoints. Every read increments `holdout_exposed_count`.

### 3. Run Confirmatory Evaluation
```python
from pathlib import Path
from v2_confirmatory.runner import run_confirmatory, default_workspace
from breakout_research.data.fetcher import DataFetcher

workspace = default_workspace(Path("."))
fetcher = DataFetcher()

def fetch_rows(symbol: str, start_ms: int, end_ms: int):
    return fetcher.fetch_klines(symbol, "1h", start_time=start_ms, end_time=end_ms)

report = run_confirmatory(workspace, fetch_rows=fetch_rows)
```

### 4. Verify Outputs
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```

### 5. Produce v2 Holdout Report
The report must include all fields from `configs/research_v2.json` → `holdout.v2_holdout_report_required_fields`:
- universe_version, snapshot_id, candidate_manifest_path, candidate_manifest_hash
- confirmatory_window_start_utc, confirmatory_window_end_utc
- candles_evaluated, exposure_count, per_asset_outcomes, comparability_statement

## Promotion Criteria (All Must Pass)
Per frozen specification `configs/research_v2.json`:
1. `net_total_return > 0` at baseline costs (1x) over confirmatory window
2. `net_total_return > 0` at 2x costs over confirmatory window
3. `closed_trades >= 30` over confirmatory window
4. Evaluated parameters byte-identical to frozen v2 candidate manifest entry

## Status Assignment
- Pass all criteria → `PROVISIONAL_HISTORICAL_SURVIVAL`
- Fail any criterion → `REJECTED_ON_HOLDOUT`
- Zero trades → `INCONCLUSIVE`
- 1-29 trades → `REJECTED_ON_HOLDOUT`

## Critical Constraints
- **Single attempt:** Authorization permits exactly one logical run
- **No v1/v2-selection writes:** Output paths are strictly `*_v2_confirmatory*`
- **No retuning:** Use frozen configurations exactly; no re-ranking on window
- **Exposure counting:** Every window candle read increments `holdout_exposed_count`
- **Abort rules:** Abort before first payload read rolls back; abort after burns the window

## Success Definition
All 14 assets evaluated, holdout report produced, verifiers pass, no forbidden paths touched.

## Deliverables
1. `research/v2_confirmatory_window_manifest.json` — retrieved window data
2. `research/shards_v2_confirmatory/` — result shard
3. `research/ledger_v2_confirmatory.json` — evaluation ledger
4. `research/results_manifest_v2_confirmatory.json` — results manifest
5. `research/results_v2_confirmatory.jsonl` — result stream
6. `research_state/checkpoint_v2_confirmatory.json` — checkpoint with exposure
7. `reports/confirmatory_evaluation_v2.json` — structured report
8. `reports/confirmatory_report_v2.md` — human-readable report

## Authorization
This task requires the recorded decision and evidence per `configs/research_v2.json` → `authorization.unblocking_condition`. The confirmatory authorization (`configs/research_v2_confirmatory_authorization_1.json`) is already frozen and permits this run.

## In-Scope Assets (14)
| Asset | Config ID |
|-------|-----------|
| ADAUSDT | cfg_0073 |
| AVAXUSDT | cfg_0246 |
| BNBUSDT | cfg_0089 |
| DOGEUSDT | cfg_0736 |
| ETHUSDT | cfg_1241 |
| HBARUSDT | cfg_0772 |
| LTCUSDT | cfg_0084 |
| NEARUSDT | cfg_1564 |
| SOLUSDT | cfg_0732 |
| SUIUSDT | cfg_0507 |
| UNIUSDT | cfg_1570 |
| XLMUSDT | cfg_0124 |
| XRPUSDT | cfg_0041 |
| ZECUSDT | cfg_0270 |

## Out-of-Scope Assets (Reported, Not Dropped)
- BCHUSDT — INSUFFICIENT_EVIDENCE
- BTCUSDT — NO_CANDIDATE
- LINKUSDT — INSUFFICIENT_EVIDENCE
- TRXUSDT — INSUFFICIENT_EVIDENCE