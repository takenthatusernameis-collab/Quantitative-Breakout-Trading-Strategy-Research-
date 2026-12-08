# Task: v2 Confirmatory Window Evaluation (Execute After Window Completes)

## Objective

Evaluate the 14 frozen v2 candidates over the fresh 90-day (2,160 hour) confirmatory window per the v2 promotion rule in `configs/research_v2.json`.

## Context

**Window Status:** The v2 confirmatory window started at 2026-10-19T22:00:00Z and requires 2,160 closed hourly candles (90 days). The earliest possible end is **2027-01-17T22:00:00Z**.

**Current Date:** Check the current date. If it is **before 2027-01-17T22:00:00Z**, the window has NOT completed — do NOT attempt to run the evaluation. The readiness test will fail.

If the current date is **on or after 2027-01-17T22:00:00Z**, the window has completed and the evaluation may proceed.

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

1. **Verify window readiness** using the metadata-only probe:
   ```python
   from v2_confirmatory.window import metadata_probe, readiness
   probe_result = metadata_probe(["ADAUSDT", "AVAXUSDT", "BNBUSDT", "DOGEUSDT",
                                  "ETHUSDT", "HBARUSDT", "LTCUSDT", "NEARUSDT",
                                  "SOLUSDT", "SUIUSDT", "UNIUSDT", "XLMUSDT",
                                  "XRPUSDT", "ZECUSDT", "BTCUSDT"])
   readiness_record = readiness("2026-10-19T22:00:00Z", probe_result, [...], 2160)
   ```
   This must pass before any candle is read.

2. **Retrieve confirmatory window candles** for all 14 in-scope assets + benchmark:
   - Window: 2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z
   - Interval: 1h, closed candles only
   - Use `src/breakout_research/data/fetcher.DataFetcher`
   - Every read increments `holdout_exposed_count`

3. **Run confirmatory evaluation**:
   ```python
   from v2_confirmatory.runner import run_confirmatory, default_workspace
   from breakout_research.data.fetcher import DataFetcher

   workspace = default_workspace(Path("."))
   fetcher = DataFetcher()

   def fetch_rows(symbol, start_ms, end_ms):
       return fetcher.fetch_klines(symbol, "1h", start_time=start_ms, end_time=end_ms)

   report = run_confirmatory(workspace, fetch_rows=fetch_rows)
   ```

4. **Verify outputs**:
   ```bash
   python3 scripts/verify_v2_confirmatory_path.py
   python3 scripts/verify_v2_confirmatory_runbook_1.py
   ```

5. **Produce v2 holdout report** with all required fields per `holdout.v2_holdout_report_required_fields`.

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
- **Single use** — each confirmatory window candle read increments holdout_exposed_count
- **No retuning** — parameters must be byte-identical to frozen manifest
- **No ranking on holdout** — promotion is pass/fail per criteria, not comparative
- **Reporting obligation** — Every evaluated asset and candidate is reported, including zero-trade, excluded and failed outcomes. Negative and inconclusive results are never discarded.

## Expected Outputs

- Updated v2 holdout report (`reports/confirmatory_evaluation_v2.json`)
- Updated ledger/checkpoint with `holdout_exposed_count` (`research/ledger_v2_confirmatory.json`, `research_state/checkpoint_v2_confirmatory.json`)
- Per-asset outcomes with status vocabulary
- Window manifest (`research/v2_confirmatory_window_manifest.json`)
- Results stream (`research/results_v2_confirmatory.jsonl`)
- Results manifest (`research/results_manifest_v2_confirmatory.json`)
- Shard (`research/shards_v2_confirmatory/v2-confirmatory-campaign/shard_000000.jsonl`)
- Markdown report (`reports/confirmatory_report_v2.md`)

## Reference Files

- `configs/research_v2.json` — v2 specification (holdout, promotion_rule, selection)
- `research/v2_selected_configurations_manifest.json` — frozen selected configurations (14 entries)
- `research/universe_manifest_v2.json` — v2 universe with snapshot identity
- `research/data_manifest_v2.json` — v2 data provenance
- `research/ledger_v2.json` — v2 selection ledger
- `configs/research_v2_confirmatory_authorization_1.json` — authorization for one logical run
- `src/v2_confirmatory/runner.py` — execution entry point

## Verification After Completion

Run the offline verifier:
```bash
python3 scripts/verify_research_v2_spec.py
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```

---

**IMPORTANT:** Do not attempt to run this task before 2027-01-17T22:00:00Z. The readiness test will fail and the authorization explicitly forbids reading candles before the window exists.