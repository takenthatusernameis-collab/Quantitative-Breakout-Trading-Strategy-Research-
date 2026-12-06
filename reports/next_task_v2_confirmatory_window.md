# Task: v2 Confirmatory Window Evaluation

## Objective

Evaluate the 14 frozen v2 candidates over the fresh 90-day (2,160 hour) confirmatory window per the v2 promotion rule in `configs/research_v2.json`.

## Context

The v2 prerequisites are complete:
- P1: Preregistered v2 specification ✓ (configs/research_v2.json)
- P2: v2 universe manifest ✓ (research/universe_manifest_v2.json)
- P3: v2 data manifest ✓ (research/data_manifest_v2.json)
- P4: v2 candidate manifest frozen ✓ (research/candidate_manifest_v2_universe.json)

The v2 candidate manifest contains 14 candidates (one per asset) selected under the unchanged v1 selection block. The confirmatory window starts now and requires a fresh, unexposed 90-day window of hourly candles.

## Required Work

1. **Retrieve confirmatory window candles** for all 18 validated v2 assets (14 with candidates + 4 without) from Binance spot, covering the period after the candidate freeze timestamp
2. **Evaluate each of the 14 candidates** against the promotion criteria:
   - net_total_return > 0 at baseline costs (1x) over the confirmatory window
   - net_total_return > 0 at 2x costs over the confirmatory window
   - closed_trades >= 30 over the confirmatory window
   - evaluated parameters byte-identical to frozen v2 candidate manifest entry
3. **Produce v2 holdout report** with all required fields per `holdout.v2_holdout_report_required_fields`
4. **Record outcomes** for all 14 candidates + 4 assets without candidates (per reporting obligation: "Every evaluated asset and candidate is reported, including zero-trade, excluded and failed outcomes. Negative and inconclusive results are never discarded.")

## Key Constraints

- **No v1 holdout reuse** — the v1 holdout (EXPOSED_OR_UNKNOWN) is never reused
- **Fresh window only** — confirmatory window data must not overlap with data used for candidate selection
- **Single use** — each confirmatory window candle read increments holdout_exposed_count
- **No retuning** — parameters must be byte-identical to frozen manifest
- **No ranking on holdout** — promotion is pass/fail per criteria, not comparative

## Authorization Required

This work requires explicit authorization per `configs/research_v2.json` → `authorization.unblocking_condition` and `authorization.next_session_authorization`. Confirm authorization exists before proceeding.

## Reference Files

- `configs/research_v2.json` — v2 specification (holdout, promotion_rule, selection)
- `research/candidate_manifest_v2_universe.json` — frozen candidates (14 entries)
- `research/universe_manifest_v2.json` — v2 universe with snapshot identity
- `research/data_manifest_v2.json` — v2 data provenance
- `research/ledger_v2.json` — v2 selection ledger (shows config_ids and selection details)

## Expected Outputs

- Updated v2 holdout report (new artifact)
- Updated ledger/checkpoint with holdout_exposed_count
- Per-asset outcomes with status vocabulary: CANDIDATE_PENDING_HOLDOUT → PROVISIONAL_HISTORICAL_SURVIVAL / REJECTED_ON_HOLDOUT / INCONCLUSIVE

## Verification

Run the offline verifier after completion:
```bash
python3 scripts/verify_research_v2_spec.py
```