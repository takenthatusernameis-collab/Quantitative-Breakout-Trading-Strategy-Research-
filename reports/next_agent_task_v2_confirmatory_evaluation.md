# Task: v2 Confirmatory Window Evaluation

## Objective
Execute the v2 confirmatory evaluation for the 14 frozen candidate configurations once the 90-day confirmatory window completes (after **2027-01-17T22:00:00Z**).

## Prerequisites (Already Complete & Hash-Bound)
- `configs/research_v2.json` — SPEC FROZEN
- `research/universe_manifest_v2.json` — P2 DELIVERED
- `research/data_manifest_v2.json` — P3 DELIVERED
- `configs/research_v2_candidate_freeze.json` — P4 DELIVERED
- `research/v2_selected_configurations_manifest.json` — SELECTION DELIVERED
- `configs/research_v2_confirmatory_protocol.json` — PROTOCOL FROZEN
- `configs/research_v2_confirmatory_protocol_amendment_1.json` — AMENDMENT FROZEN
- `configs/research_v2_confirmatory_authorization_1.json` — AUTHORIZATION FROZEN (permits **at most one logical run**)
- `configs/research_v2_confirmatory_runbook_1.json` — RUNBOOK FROZEN
- `configs/research_v2_confirmatory_code_hash_amendment_1.json` — CODE HASH AMENDMENT FROZEN
- `src/v2_confirmatory/` — EXECUTION PATH DELIVERED

## Confirmatory Window Definition
- **Start:** 2026-10-19T22:00:00Z (first UTC hour after candidate freeze)
- **End:** 2027-01-17T22:00:00Z (minimum 2,160 hours / 90 days)
- **In-scope assets:** 14 (ADAUSDT, AVAXUSDT, BNBUSDT, DOGEUSDT, ETHUSDT, HBARUSDT, LTCUSDT, NEARUSDT, SOLUSDT, SUIUSDT, UNIUSDT, XLMUSDT, XRPUSDT, ZECUSDT)
- **Out-of-scope:** BCHUSDT, BTCUSDT, LINKUSDT, TRXUSDT (no candidates selected)

## Execution Steps

### 1. Verify Window Completion
Confirm current time is **after 2027-01-17T22:00:00Z**. Do not proceed earlier.

### 2. Fetch Confirmatory Window Data
```python
from breakout_research.data.fetcher import DataFetcher

fetcher = DataFetcher()
start_ms = 1771413600000  # 2026-10-19T22:00:00Z
end_ms = 1705500000000    # 2027-01-17T22:00:00Z

# For each of the 14 in-scope assets + BTCUSDT (benchmark):
rows = fetcher.fetch_klines(symbol, "1h", start_time=start_ms, end_time=end_ms)
# Record every read in holdout_exposed_count
```

### 3. Run Confirmatory Evaluation
```python
from v2_confirmatory.runner import run_confirmatory, default_workspace
from pathlib import Path

workspace = default_workspace(Path("."))

def fetch_rows(symbol, start_ms, end_ms):
    return fetcher.fetch_klines(symbol, "1h", start_time=start_ms, end_time=end_ms)

report = run_confirmatory(workspace, fetch_rows=fetch_rows)
```

### 4. Verify Outputs
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```

### 5. Produce v2 Holdout Report
Generate report with all fields per `holdout.v2_holdout_report_required_fields` in `configs/research_v2.json`.

## Promotion Criteria (All Must Pass)
Per `configs/research_v2.json` → `holdout.promotion_rule.criteria`:
1. `net_total_return > 0` at baseline costs (1x) over confirmatory window
2. `net_total_return > 0` at 2x costs over confirmatory window
3. `closed_trades >= 30` over confirmatory window
4. Evaluated parameters byte-identical to frozen v2 candidate manifest entry

## Status Vocabulary
- `CANDIDATE_PENDING_HOLDOUT` — initial status
- `PROVISIONAL_HISTORICAL_SURVIVAL` — passed all confirmatory criteria
- `REJECTED_ON_HOLDOUT` — failed any confirmatory criterion
- `INCONCLUSIVE` — zero trades or insufficient data

## Hard Constraints
- **Single use** — authorization permits at most one logical run
- **No v1 holdout reuse** — v1 holdout (EXPOSED_OR_UNKNOWN) never reused
- **Fresh window only** — no overlap with data used for candidate selection
- **No retuning** — parameters must be byte-identical to frozen manifest
- **No ranking on holdout** — promotion is pass/fail, not comparative
- **Write isolation** — outputs only to v2 confirmatory paths

## Expected Verification Output
The offline verifiers will show **known hash mismatches** (documented in handoff):
- Source tree canonical digest drift (checkout enumeration order)
- `research/candidate_manifest_v2.json` hash mismatch (pre-existing)
- `research/universe_manifest_v2.json` hash mismatch
- `configs/research_v2_execution.json` hash mismatch
- V1 campaign authorization code hash changed (pre-existing)

These are expected and do not block evaluation.

## Success Criteria
- All 14 candidates evaluated against confirmatory window
- Promotion criteria applied per configuration
- v2 holdout report produced with required fields
- Both offline verifiers pass (excluding known mismatches)

---

**This task is blocked until after 2027-01-17T22:00:00Z.** Do not attempt execution before the confirmatory window completes.