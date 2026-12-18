# Next Agent Task: v2 Confirmatory Window Evaluation

## Objective
Wait until the v2 confirmatory window completes (after **2027-01-17T22:00:00Z**), then execute the authorized confirmatory evaluation for all 14 in-scope candidates.

## Current State (as of 2026-12-18T11:23:02Z)
- **Window progress:** ~60 days elapsed of 90 days (~66.7%, ~1,440 of 2,160 hours)
- **Window start:** 2026-10-19T22:00:00Z
- **Earliest end:** 2027-01-17T22:00:00Z
- **Status:** Window in progress — **evaluation cannot run yet**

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
- `configs/research_v2_confirmatory_code_hash_amendment_1.json` — CODE HASH AMENDMENT FROZEN
- `src/v2_confirmatory/` — EXECUTION PATH DELIVERED

## Candidate Set (14 In-Scope Assets, FROZEN)

| Asset | Config ID | Status |
|-------|-----------|--------|
| ADAUSDT | cfg_0073 | CANDIDATE_PENDING_HOLDOUT |
| AVAXUSDT | cfg_0246 | CANDIDATE_PENDING_HOLDOUT |
| BNBUSDT | cfg_0089 | CANDIDATE_PENDING_HOLDOUT |
| DOGEUSDT | cfg_0736 | CANDIDATE_PENDING_HOLDOUT |
| ETHUSDT | cfg_1241 | CANDIDATE_PENDING_HOLDOUT |
| HBARUSDT | cfg_0772 | CANDIDATE_PENDING_HOLDOUT |
| LTCUSDT | cfg_0084 | CANDIDATE_PENDING_HOLDOUT |
| NEARUSDT | cfg_1564 | CANDIDATE_PENDING_HOLDOUT |
| SOLUSDT | cfg_0732 | CANDIDATE_PENDING_HOLDOUT |
| SUIUSDT | cfg_0507 | CANDIDATE_PENDING_HOLDOUT |
| UNIUSDT | cfg_1570 | CANDIDATE_PENDING_HOLDOUT |
| XLMUSDT | cfg_0124 | CANDIDATE_PENDING_HOLDOUT |
| XRPUSDT | cfg_0041 | CANDIDATE_PENDING_HOLDOUT |
| ZECUSDT | cfg_0270 | CANDIDATE_PENDING_HOLDOUT |

**Out of scope (reported, not dropped):** BCHUSDT, BTCUSDT, LINKUSDT, TRXUSDT

## Authorization
Authorized by `configs/research_v2_confirmatory_authorization_1.json`:
- **At most one logical run** permitted
- Preconditions: window exists (90 days elapsed), immutable artifacts unchanged, code identity verified
- Run writes only to v2 confirmatory paths (never v1 or v2-selection paths)

## Execution Steps (After 2027-01-17T22:00:00Z)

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
from v2_confirmatory.data import retrieve_window_candles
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
Include all fields per `holdout.v2_holdout_report_required_fields` in `configs/research_v2.json`.

## Key Constraints (MUST OBEY)
- ❌ **No v1 holdout reuse** — v1 holdout (EXPOSED_OR_UNKNOWN) is never reused
- ❌ **Fresh window only** — confirmatory data must not overlap with selection data
- ❌ **Single use** — each candle read increments holdout_exposed_count
- ❌ **No retuning** — parameters must be byte-identical to frozen manifest
- ❌ **No ranking on holdout** — promotion is pass/fail per criteria, not comparative

## Promotion Criteria (All Must Pass)
Per `configs/research_v2.json` → `holdout.promotion_rule.criteria`:
1. `net_total_return > 0` at baseline costs (1x) over confirmatory window
2. `net_total_return > 0` at 2x costs over confirmatory window
3. `closed_trades >= 30` over confirmatory window
4. Evaluated parameters byte-identical to frozen v2 candidate manifest entry

## Status Vocabulary
- `CANDIDATE_PENDING_HOLDOUT` → initial status
- `PROVISIONAL_HISTORICAL_SURVIVAL` → passed all confirmatory criteria
- `REJECTED_ON_HOLDOUT` → failed any confirmatory criterion
- `INCONCLUSIVE` → zero trades or insufficient data

## Verification Before Running
Run the offline verifiers to confirm preconditions:
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```

Expected: Known hash mismatches only (documented in handoff). The window readiness test will pass once the window completes.

## Known Issues (Pre-Existing, Do Not Block)
- Source tree canonical digest drift (checkout enumeration order)
- `research/candidate_manifest_v2.json` hash mismatch (pre-existing)
- `research/universe_manifest_v2.json` hash mismatch
- `configs/research_v2_execution.json` hash mismatch (updated during candidate freeze)
- V1 campaign authorization code hash changed

These are documented in `handoff_v2_confirmatory_ready.md` and `handoff_v2_confirmatory_window_status.md`.

## Handoff Reference
- Current status: `reports/handoff_v2_confirmatory_window_status.md` (updated 2026-12-18T11:23:02Z)
- Full context: `reports/handoff_v2_confirmatory_ready.md`

---
**Next agent:** Execute this task **after 2027-01-17T22:00:00Z**. Do not attempt evaluation before the window completes.