# Next Agent Task: v2 Confirmatory Window Monitoring & Evaluation

## Objective
Monitor the v2 confirmatory window progress and execute the confirmatory evaluation once the 90-day window completes (after **2027-01-17T22:00:00Z**).

## Current Status (as of 2026-12-15T08:48:42Z)
- **Window start:** 2026-10-19T22:00:00Z
- **Window end:** 2027-01-17T22:00:00Z
- **Progress:** ~57 days elapsed (~63.4%, ~1,370 of 2,160 hours)
- **Status:** Window in progress — **evaluation blocked until after 2027-01-17T22:00:00Z**

## Prerequisites (ALL COMPLETE & HASH-BOUND)
- v2 specification: `configs/research_v2.json` ✅
- v2 universe manifest: `research/universe_manifest_v2.json` ✅
- v2 data manifest: `research/data_manifest_v2.json` ✅
- v2 candidate freeze: `configs/research_v2_candidate_freeze.json` ✅
- v2 selected configurations: `research/v2_selected_configurations_manifest.json` ✅ (14 candidates)
- v2 confirmatory protocol: `configs/research_v2_confirmatory_protocol.json` ✅
- v2 protocol amendment: `configs/research_v2_confirmatory_protocol_amendment_1.json` ✅
- v2 authorization: `configs/research_v2_confirmatory_authorization_1.json` ✅ (1 run max)
- v2 runbook: `configs/research_v2_confirmatory_runbook_1.json` ✅
- v2 execution path: `src/v2_confirmatory/` ✅

## Candidate Set (14 frozen configurations)
| Asset | Config ID |
|---|---|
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

Assets without candidates (reported, not dropped): BCHUSDT, BTCUSDT, LINKUSDT, TRXUSDT

## Next Actions (when window completes after 2027-01-17T22:00:00Z)

### 1. Fetch Confirmatory Window Data
```python
from breakout_research.data.fetcher import DataFetcher

fetcher = DataFetcher()
# Window: 2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z
# Interval: 1h, closed candles only
# Record every read in holdout_exposed_count
```

### 2. Run Confirmatory Evaluation
```python
from v2_confirmatory.runner import run_confirmatory, default_workspace
from breakout_research.data.fetcher import DataFetcher
from pathlib import Path

workspace = default_workspace(Path("."))
fetcher = DataFetcher()

def fetch_rows(symbol, start_ms, end_ms):
    return fetcher.fetch_klines(symbol, "1h", start_time=start_ms, end_time=end_ms)

report = run_confirmatory(workspace, fetch_rows=fetch_rows)
```

### 3. Verify Outputs
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```

### 4. Produce v2 Holdout Report
Include all fields per `holdout.v2_holdout_report_required_fields` in `configs/research_v2.json`

## Promotion Criteria (ALL MUST PASS)
Per `configs/research_v2.json` → `holdout.promotion_rule.criteria`:
1. `net_total_return > 0` at baseline costs (1x) over confirmatory window
2. `net_total_return > 0` at 2x costs over confirmatory window
3. `closed_trades >= 30` over confirmatory window
4. Evaluated parameters byte-identical to frozen v2 candidate manifest entry

## Status Vocabulary
- `CANDIDATE_PENDING_HOLDOUT` — initial
- `PROVISIONAL_HISTORICAL_SURVIVAL` — passed all confirmatory criteria
- `REJECTED_ON_HOLDOUT` — failed any confirmatory criterion
- `INCONCLUSIVE` — zero trades or insufficient data

## Key Constraints
- **No v1 holdout reuse** — v1 holdout (EXPOSED_OR_UNKNOWN) never reused
- **Fresh window only** — confirmatory data must not overlap with candidate selection data
- **Single use** — each confirmatory window candle read increments `holdout_exposed_count`
- **No retuning** — parameters must be byte-identical to frozen manifest
- **No ranking on holdout** — promotion is pass/fail per criteria, not comparative

## Verification (run anytime, read-only)
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```

Expected: Same known failures (source tree canonical digest drift, pre-existing v1 artifact hash mismatches). Window readiness test fails until 2027-01-17T22:00:00Z.

## Handoff Reference
See `reports/handoff_v2_confirmatory_window_status.md` for detailed status.