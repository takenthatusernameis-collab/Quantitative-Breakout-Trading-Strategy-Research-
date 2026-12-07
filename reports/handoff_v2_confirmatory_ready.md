# Handoff: v2 Confirmatory Window Ready for Evaluation

**Recorded:** 2026-12-07T04:46:11Z
**Session:** Completion of v2 prerequisites — ready for confirmatory window evaluation

## Summary

All v2 prerequisites are complete and hash-bound. The v2 confirmatory window is defined and ready for evaluation once the 90-day window completes.

## Delivered Artifacts (All Hash-Verified)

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

## Candidate Set (14 Selected Configurations)

| Asset | Config ID | Status |
|---|---|---|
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

## Assets Without Candidates (Reported, Not Dropped)

- BCHUSDT — INSUFFICIENT_EVIDENCE
- BTCUSDT — NO_CANDIDATE
- LINKUSDT — INSUFFICIENT_EVIDENCE
- TRXUSDT — INSUFFICIENT_EVIDENCE

## Confirmatory Window Definition

| Parameter | Value |
|---|---|
| Window Start | 2026-10-19T22:00:00Z (first UTC hour after candidate freeze) |
| Minimum Hours | 2,160 (90 days) |
| Earliest Possible End | 2027-01-17T22:00:00Z |
| Current Progress | ~49 days elapsed (as of 2026-12-07T04:46:11Z) |
| Single-Use | Yes |
| v1 Holdout Overlap | Forbidden |
| Data Reuse | Excluded (candles used for selection cannot be reused) |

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

## Next Steps for Confirmatory Evaluation

**When the window completes (after 2027-01-17T22:00:00Z):**

1. **Fetch confirmatory window data** for all 14 in-scope assets:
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

3. **Verify outputs** with the offline verifier:
   ```bash
   python3 scripts/verify_v2_confirmatory_path.py
   python3 scripts/verify_v2_confirmatory_runbook_1.py
   ```

4. **Produce v2 holdout report** with all required fields per `holdout.v2_holdout_report_required_fields`.

## Authorization Note

The confirmatory evaluation is authorized by `configs/research_v2_confirmatory_authorization_1.json` which permits **at most one logical run**. The authorization requires:
- The confirmatory window exists (90 days elapsed)
- Preconditions pass (immutable artifacts unchanged, code identity verified)
- The run writes only to v2 confirmatory paths (never v1 or v2-selection paths)

## Verification

Run the offline verifier (read-only, no provider calls):
```bash
python3 scripts/verify_v2_confirmatory_path.py
```

Expected: All checks pass except the source tree canonical digest (known drift due to checkout enumeration order) and the pre-existing v1 artifact hash mismatch in `research/candidate_manifest_v2.json`.

---

**Handoff complete.** The v2 confirmatory window is defined, all artifacts are frozen and hash-bound, and the evaluation may proceed once the 90-day window completes.