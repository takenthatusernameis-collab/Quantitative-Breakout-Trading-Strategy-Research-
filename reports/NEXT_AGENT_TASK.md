# Next Agent Task: v2 Confirmatory Evaluation

**Target Start:** After 2027-01-17T22:00:00Z (when 90-day confirmatory window completes)
**Prerequisites:** All v2 artifacts frozen and hash-bound; 14 candidates selected; confirmatory window defined

## Objective

Execute the v2 confirmatory evaluation using the delivered execution path (`src/v2_confirmatory/`) against the fresh 90-day holdout window (2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z), then produce the v2 holdout report.

## Required Steps

1. **Verify window completion**
   - Confirm current UTC time is after 2027-01-17T22:00:00Z
   - Run offline verifiers to confirm preconditions:
     ```bash
     python3 scripts/verify_v2_confirmatory_path.py
     python3 scripts/verify_v2_confirmatory_runbook_1.py
     ```
   - Expect known hash mismatches only (documented in `handoff_v2_confirmatory_window_status.md`)

2. **Fetch confirmatory window data** for all 14 in-scope assets:
   - Use `src/breakout_research/data/fetcher.DataFetcher`
   - Window: 2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z
   - Interval: 1h, closed candles only
   - Record every read in `holdout_exposed_count` (per `configs/research_v2_confirmatory_authorization_1.json`)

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

4. **Verify outputs** with offline verifiers:
   ```bash
   python3 scripts/verify_v2_confirmatory_path.py
   python3 scripts/verify_v2_confirmatory_runbook_1.py
   ```

5. **Produce v2 holdout report** with all required fields per `holdout.v2_holdout_report_required_fields` in `configs/research_v2.json`.

## Critical Constraints (from authorization)

- **No v1 holdout reuse** — the v1 holdout (`EXPOSED_OR_UNKNOWN`) is never reused
- **Fresh window only** — confirmatory window data must not overlap with data used for candidate selection
- **Single use** — each confirmatory window candle read increments `holdout_exposed_count`
- **No retuning** — parameters must be byte-identical to frozen manifest (`research/v2_selected_configurations_manifest.json`)
- **No ranking on holdout** — promotion is pass/fail per criteria, not comparative
- **At most one logical run** — `configs/research_v2_confirmatory_authorization_1.json` permits exactly one attempt

## Promotion Criteria (all must pass)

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

## Handoff Reference

Current status: `reports/handoff_v2_confirmatory_window_status.md` (updated 2026-12-09T01:29:51Z)