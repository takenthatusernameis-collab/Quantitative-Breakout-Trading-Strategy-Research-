# Task: v2 Confirmatory Window Evaluation (Execute After Window Completes)

## Objective

Evaluate the 14 frozen v2 candidates over the fresh 90-day (2,160 hour) confirmatory window per the v2 promotion rule in `configs/research_v2.json`.

## Context

**Window Status:** The v2 confirmatory window started at 2026-10-19T22:00:00Z and requires 2,160 closed hourly candles (90 days). The earliest possible end is **2027-01-17T22:00:00Z**.

**Current Date Check:** Before starting, verify the current UTC time is **on or after 2027-01-17T22:00:00Z**. If it is before this date, the window has NOT completed — do NOT attempt to run the evaluation. The readiness test will fail.

**Last Status Check:** 2026-12-09T02:16:51Z — window was at ~56.7% completion (51 days elapsed of 90).

## Prerequisites (All Complete)

- ✅ P1: Preregistered v2 specification (`configs/research_v2.json`)
- ✅ P2: v2 universe manifest (`research/universe_manifest_v2.json`)
- ✅ P3: v2 data manifest (`research/data_manifest_v2.json`)
- ✅ P4: v2 candidate manifest frozen (`configs/research_v2_candidate_freeze.json`)
- ✅ Selected configurations manifest (`research/v2_selected_configurations_manifest.json`)
- ✅ Confirmatory protocol (`configs/research_v2_confirmatory_protocol.json`)
- ✅ Protocol amendment (`configs/research_v2_confirmatory_protocol_amendment_1.json`)
- ✅ Authorization for one logical run (`configs/research_v2_confirmatory_authorization_1.json`)
- ✅ Confirmatory runbook (`configs/research_v2_confirmatory_runbook_1.json`)
- ✅ Execution path delivered (`src/v2_confirmatory/`)

## Required Work (Only When Window Complete)

### 1. Verify Window Readiness

Use the metadata-only probe (no provider calls):
```python
from v2_confirmatory.window import metadata_probe, readiness

probe_result = metadata_probe([
    "ADAUSDT", "AVAXUSDT", "BNBUSDT", "DOGEUSDT",
    "ETHUSDT", "HBARUSDT", "LTCUSDT", "NEARUSDT",
    "SOLUSDT", "SUIUSDT", "UNIUSDT", "XLMUSDT",
    "XRPUSDT", "ZECUSDT", "BTCUSDT"
])

readiness_record = readiness(
    "2026-10-19T22:00:00Z",
    probe_result,
    ["ADAUSDT", "AVAXUSDT", "BNBUSDT", "DOGEUSDT",
     "ETHUSDT", "HBARUSDT", "LTCUSDT", "NEARUSDT",
     "SOLUSDT", "SUIUSDT", "UNIUSDT", "XLMUSDT",
     "XRPUSDT", "ZECUSDT"],
    2160
)
```
This must pass before any candle is read.

### 2. Retrieve Confirmatory Window Candles

For all 14 in-scope assets + benchmark:
- Window: 2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z
- Interval: 1h, closed candles only
- Use `src/breakout_research/data/fetcher.DataFetcher`
- Every read increments `holdout_exposed_count`

### 3. Run Confirmatory Evaluation

```python
from v2_confirmatory.runner import run_confirmatory, default_workspace
from breakout_research.data.fetcher import DataFetcher

workspace = default_workspace(Path("."))
fetcher = DataFetcher()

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

Include all required fields per `holdout.v2_holdout_report_required_fields` in `configs/research_v2.json`.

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

## Key Constraints

- **No v1 holdout reuse** — the v1 holdout (EXPOSED_OR_UNKNOWN) is never reused
- **Fresh window only** — confirmatory window data must not overlap with data used for candidate selection
- **Single use** — each confirmatory window candle read increments `holdout_exposed_count`
- **No retuning** — parameters must be byte-identical to frozen manifest
- **No ranking on holdout** — promotion is pass/fail per criteria, not comparative
- **Reporting obligation** — Every evaluated asset and candidate is reported, including zero-trade, excluded and failed outcomes. Negative and inconclusive results are never discarded.
- **At most one logical run** — `configs/research_v2_confirmatory_authorization_1.json` permits exactly one attempt

## Assets In Scope (14 candidates)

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

## Assets Out of Scope (reported, not dropped)

- BCHUSDT — INSUFFICIENT_EVIDENCE
- BTCUSDT — NO_CANDIDATE
- LINKUSDT — INSUFFICIENT_EVIDENCE
- TRXUSDT — INSUFFICIENT_EVIDENCE

## Key Artifacts (hash-verified)

- `configs/research_v2.json` — specification
- `configs/research_v2_confirmatory_protocol.json` — protocol
- `configs/research_v2_confirmatory_protocol_amendment_1.json` — criterion precedence
- `configs/research_v2_confirmatory_authorization_1.json` — authorization (1 run max)
- `configs/research_v2_confirmatory_runbook_1.json` — runbook
- `configs/research_v2_confirmatory_code_hash_amendment_1.json` — code hash rotation
- `research/v2_selected_configurations_manifest.json` — 14 frozen candidates
- `src/v2_confirmatory/` — execution path (digest: `277a4bbec286b581ccb415fd88bb362ca2151e1b67745df23ad6802cee0ed4c9`)

## Forbidden Paths

The confirmatory evaluation must NEVER write to:
- Any v1 path (`research/results_shards/`, `research/results_manifest.json`, `research/results.jsonl`, `research_state/checkpoint.json`, `research/universe_manifest.json`, `research/data_manifest.json`, `research/candidate_manifest.json`, `research/candidate_manifest_v2.json`, `configs/research_v1.json`)
- Any v2 selection path (`research/shards_v2/`, `research/ledger_v2.json`, `research/results_manifest_v2.json`, `research/results_v2.jsonl`, `research_state/checkpoint_v2.json`)

Output must go only to v2 confirmatory paths as defined in the authorization.

## Expected Outputs

- Updated v2 holdout report (`reports/confirmatory_evaluation_v2.json`)
- Updated ledger/checkpoint with `holdout_exposed_count` (`research/ledger_v2_confirmatory.json`, `research_state/checkpoint_v2_confirmatory.json`)
- Per-asset outcomes with status vocabulary
- Window manifest (`research/v2_confirmatory_window_manifest.json`)
- Results stream (`research/results_v2_confirmatory.jsonl`)
- Results manifest (`research/results_manifest_v2_confirmatory.json`)
- Shard (`research/shards_v2_confirmatory/v2-confirmatory-campaign/shard_000000.jsonl`)
- Markdown report (`reports/confirmatory_report_v2.md`)

## Verification After Completion

Run the offline verifier:
```bash
python3 scripts/verify_research_v2_spec.py
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```

## Reference

Current status: `reports/handoff_v2_confirmatory_window_status.md` (updated 2026-12-09T02:16:51Z)

---

**IMPORTANT:** Do not attempt to run this task before 2027-01-17T22:00:00Z. The readiness test will fail and the authorization explicitly forbids reading candles before the window exists.