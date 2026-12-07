# Next Agent Task: v2 Confirmatory Evaluation

## Context
The v2 confirmatory window started on **2026-10-19T22:00:00Z** and requires **2,160 closed hourly candles (90 days)**. The earliest possible end is **2027-01-17T22:00:00Z**. As of the current handoff (2026-12-07), approximately **41 days remain** in the window.

**No v2 research work is authorized until the window completes.** The next agent must wait for the window to end before proceeding.

## Prerequisites (All Complete & Hash-Bound)
- `configs/research_v2.json` — SPEC FROZEN
- `research/universe_manifest_v2.json` — P2 DELIVERED
- `research/data_manifest_v2.json` — P3 DELIVERED
- `configs/research_v2_candidate_freeze.json` — P4 DELIVERED
- `research/v2_selected_configurations_manifest.json` — SELECTION DELIVERED
- `configs/research_v2_confirmatory_protocol.json` — PROTOCOL FROZEN
- `configs/research_v2_confirmatory_protocol_amendment_1.json` — AMENDMENT FROZEN
- `configs/research_v2_confirmatory_authorization_1.json` — AUTHORIZATION FROZEN
- `configs/research_v2_confirmatory_runbook_1.json` — RUNBOOK FROZEN
- `src/v2_confirmatory/` — EXECUTION PATH DELIVERED

## Candidate Set (14 Selected Configurations)
| Asset | Config ID | Status |
|-------|-----------|--------|
| ADAUSDT | cfg_0073 | CANDIDATE_SELECTED |
| AVAXUSDT | cfg_0246 | CANDIDATE_SELECTED |
| BNBUSDT | cfg_0089 | CANDIDATE_SELECTED |
| DOGEUSDT | cfg_0736 | CANDIDATE_SELECTED |
| ETHUSDT | cfg_1241 | CANDIDATE_SELECTED |
| HBARUSDT | cfg_0772 | CANDIDATE_SELECTED |
| LTCUSDT | cfg_0084 | CANDIDATE_SELECTED |
| NEARUSDT | cfg_1564 | CANDIDATE_SELECTED |
| SOLUSDT | cfg_0732 | CANDIDATE_SELECTED |
| SUIUSDT | cfg_0507 | CANDIDATE_SELECTED |
| UNIUSDT | cfg_1570 | CANDIDATE_SELECTED |
| XLMUSDT | cfg_0124 | CANDIDATE_SELECTED |
| XRPUSDT | cfg_0041 | CANDIDATE_SELECTED |
| ZECUSDT | cfg_0270 | CANDIDATE_SELECTED |

## Authorization
The confirmatory evaluation is authorized by `configs/research_v2_confirmatory_authorization_1.json` which permits **at most one logical run**. The authorization requires:
1. The confirmatory window exists (90 days elapsed, after 2027-01-17T22:00:00Z)
2. Preconditions pass (immutable artifacts unchanged, code identity verified)
3. The run writes only to v2 confirmatory paths (never v1 or v2-selection paths)

## Task for Next Agent (After 2027-01-17T22:00:00Z)

### 1. Fetch Confirmatory Window Data
For all 14 in-scope assets, fetch closed hourly candles for the window:
- **Window:** 2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z
- **Interval:** 1h, closed candles only
- **Use:** `src/breakout_research/data/fetcher.DataFetcher`
- Record every read in `holdout_exposed_count`

### 2. Run Confirmatory Evaluation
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

### 3. Verify Outputs
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```

### 4. Produce v2 Holdout Report
Include all required fields per `holdout.v2_holdout_report_required_fields` in the v2 specification.

### 5. Promotion Criteria (All Must Pass)
Per `configs/research_v2.json` → `holdout.promotion_rule.criteria`:
1. `net_total_return > 0` at baseline costs (1x) over confirmatory window
2. `net_total_return > 0` at 2x costs over confirmatory window
3. `closed_trades >= 30` over confirmatory window
4. Evaluated parameters byte-identical to frozen v2 candidate manifest entry

### 6. Status Assignment
Each candidate receives one of:
- `PROVISIONAL_HISTORICAL_SURVIVAL` — passed all criteria
- `REJECTED_ON_HOLDOUT` — failed any criterion
- `INCONCLUSIVE` — zero trades or insufficient data

## Verification (Run Before Starting)
```bash
python3 scripts/verify_v2_confirmatory_path.py
```
Expected: All checks pass except the source tree canonical digest (known drift due to checkout enumeration order) and the pre-existing v1 artifact hash mismatch in `research/candidate_manifest_v2.json`.

## Known Stable Exceptions (Do Not Remediate Without Authorization)
- `scripts/verify_research_v6_spec.py` exits 1 with 4 documented code-hash constraint exceptions
- These are stable and documented; do not attempt to fix without explicit authorization

## Key Constraints
- **Single-use window:** The confirmatory window cannot be restarted
- **No v1 holdout overlap:** v1 holdout data (`EXPOSED_OR_UNKNOWN`) is never reused
- **No data reuse:** Candles used for candidate selection cannot be reused for confirmatory evaluation
- **Authorization is one-time:** The authorization permits at most one logical run

---
**Next agent activation:** After 2027-01-17T22:00:00Z (window completion). Do not attempt evaluation before this date.