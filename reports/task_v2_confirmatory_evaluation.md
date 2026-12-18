# Task: v2 Confirmatory Evaluation

**Created:** 2026-12-18T14:17:55Z
**Prerequisite:** v2 confirmatory window must be complete (≥ 2,160 closed hourly candles)
**Earliest Start:** After 2027-01-17T22:00:00Z

---

## Objective

Execute the single authorized v2 confirmatory evaluation of the 14 frozen configurations on the fresh 90-day confirmatory window, produce the holdout report, and verify outputs.

---

## Prerequisites (All Complete & Hash-Bound)

| Artifact | Hash | Status |
|---|---|---|
| `configs/research_v2.json` | `49fb08142f482e8c098ce096b876e3e12bd1644aa31b8ee6849d283ac1380721` | SPEC FROZEN |
| `research/universe_manifest_v2.json` | `2b93353f6940bbf208c2fb4a7c36e7955c98dda4c96cb8d810587a23c13cc335` | P2 DELIVERED |
| `research/data_manifest_v2.json` | `9f64d8d140c0ccc2f521296ec86d320e29b665b622034cbee8e8f878a3d6924e` | P3 DELIVERED |
| `configs/research_v2_candidate_freeze.json` | `5a56b3d801519bbda0ed534cd031d0cb4204c1c015e5accb6fbc4e9bd0ec123f` | P4 DELIVERED |
| `research/v2_selected_configurations_manifest.json` | `7acc7fe07ba4b151ee232eb70fd0a187966400005054892c184bfdd754d6d862` | SELECTION DELIVERED |
| `configs/research_v2_confirmatory_protocol.json` | `bba9539442c92e7e7f51f72ab51e9f9e82bb4c354639be79b7db0baf4b043be3` | PROTOCOL FROZEN |
| `configs/research_v2_confirmatory_protocol_amendment_1.json` | `2701c63456e080b1a8a0cbcd478d1bf4dc04d35212f4f270ea88d7460f56f377` | AMENDMENT FROZEN |
| `configs/research_v2_confirmatory_authorization_1.json` | `f411aba94231e36a4dd711376df8a182a979f20d0a248076db0d5eacfaeef943` | AUTHORIZATION FROZEN |
| `configs/research_v2_confirmatory_runbook_1.json` | `d81d919718f2f100f2e091eed8b43a4a228213313dc1dab0fc1a512e929f2a6a` | RUNBOOK FROZEN |
| `configs/research_v2_confirmatory_code_hash_amendment_1.json` | `verified` | CODE HASH AMENDMENT FROZEN |
| `src/v2_confirmatory/` | `277a4bbec286b581ccb415fd88bb362ca2151e1b67745df23ad6802cee0ed4c9` | EXECUTION PATH DELIVERED |

---

## Candidate Set (14 Selected Configurations)

| Asset | Config ID | Status |
|---|---|---|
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

**Assets without candidates (reported, not dropped):** BCHUSDT, BTCUSDT, LINKUSDT, TRXUSDT

---

## Confirmatory Window Definition

| Parameter | Value |
|---|---|
| Window Start | 2026-10-19T22:00:00Z |
| Minimum Hours | 2,160 (90 days) |
| Earliest Possible End | 2027-01-17T22:00:00Z |
| Single-Use | Yes |
| v1 Holdout Overlap | Forbidden |
| Data Reuse | Excluded |

---

## Promotion Criteria (All Must Pass)

Per `configs/research_v2.json` → `holdout.promotion_rule.criteria`:

1. `net_total_return > 0` at baseline costs (1x) over confirmatory window
2. `net_total_return > 0` at 2x costs over confirmatory window
3. `closed_trades >= 30` over confirmatory window
4. Evaluated parameters byte-identical to frozen v2 candidate manifest entry

---

## Status Vocabulary

- `CANDIDATE_PENDING_HOLDOUT` — initial status
- `PROVISIONAL_HISTORICAL_SURVIVAL` — passed all confirmatory criteria
- `REJECTED_ON_HOLDOUT` — failed any confirmatory criterion
- `INCONCLUSIVE` — zero trades or insufficient data

---

## Execution Steps

### 1. Verify Window Readiness (Offline, No Provider Calls)

```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```

**Expected:** Same known hash mismatches (source tree digest drift, pre-existing v1 artifact hashes). The `ready` field in the readiness probe must be `true`.

### 2. Fetch Confirmatory Window Data

```python
from breakout_research.data.fetcher import DataFetcher

fetcher = DataFetcher()

# Window: 2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z
# Interval: 1h, closed candles only
# Record every read in holdout_exposed_count

def fetch_rows(symbol, start_ms, end_ms):
    return fetcher.fetch_klines(symbol, "1h", start_time=start_ms, end_time=end_ms)

# Call fetch_rows for each of the 14 in-scope assets + BTCUSDT (benchmark)
```

### 3. Run Confirmatory Evaluation

```python
from v2_confirmatory.runner import run_confirmatory, default_workspace
from pathlib import Path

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

The report must include all fields listed in `configs/research_v2.json` → `holdout.v2_holdout_report_required_fields`.

Output paths (as defined in `configs/research_v2_confirmatory_authorization_1.json`):
- `reports/confirmatory_evaluation_v2.json` (full JSON report)
- `reports/confirmatory_report_v2.md` (Markdown summary)
- `research/window_manifest_v2_confirmatory.json`
- `research/shards_v2_confirmatory/`
- `research/ledger_v2_confirmatory.json`
- `research/results_manifest_v2_confirmatory.json`
- `research/results_v2_confirmatory.jsonl`
- `research_state/checkpoint_v2_confirmatory.json`

---

## Key Constraints (Enforced by Runner)

- **No v1 holdout reuse** — the v1 holdout (`EXPOSED_OR_UNKNOWN`) is never reused
- **Fresh window only** — confirmatory window data must not overlap with data used for candidate selection
- **Single use** — each confirmatory window candle read increments `holdout_exposed_count`
- **No retuning** — parameters must be byte-identical to frozen manifest
- **No ranking on holdout** — promotion is pass/fail per criteria, not comparative
- **Forbidden paths** — never write to v1 paths or v2 selection paths

---

## Authorization

The evaluation is authorized by `configs/research_v2_confirmatory_authorization_1.json` which permits **at most one logical run**. The authorization requires:

- ✅ The confirmatory window exists (90 days elapsed) — **MUST BE SATISFIED AT RUN TIME**
- ✅ Preconditions pass (immutable artifacts unchanged, code identity verified) — **KNOWN HASH MISMATCHES DOCUMENTED**
- ✅ The run writes only to v2 confirmatory paths (never v1 or v2-selection paths)

---

## Known Hash Mismatches (Expected, Documented)

These are **expected** and documented in the original handoff (`handoff_v2_confirmatory_ready.md`):

1. Source tree canonical digest drift (checkout enumeration order) — **KNOWN**
2. `research/candidate_manifest_v2.json` hash mismatch — **KNOWN PRE-EXISTING**
3. `research/universe_manifest_v2.json` hash mismatch — **KNOWN**
4. `configs/research_v2_execution.json` hash mismatch — **KNOWN** (updated during candidate freeze)
5. V1 campaign authorization code hash changed — **KNOWN** (pre-existing)

These do **not** block the confirmatory run; the authorization's immutable artifact anchors only cover v1 evidence and v2 selection outputs.

---

## Success Criteria

- All 14 configurations evaluated on the confirmatory window
- `holdout_exposed_count` incremented exactly once per asset
- Confirmatory report produced with all required fields
- Offline verifiers pass (with expected known failures only)
- No forbidden paths written

---

## Handoff Reference

See `reports/handoff_v2_confirmatory_window_status.md` for the latest window status verification.

---

**This task is ready to execute after 2027-01-17T22:00:00Z.**