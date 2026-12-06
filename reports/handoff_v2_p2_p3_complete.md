# Handoff: v2 Prerequisites P2 and P3 Complete

**Recorded:** 2026-12-06T03:46:17Z
**Session:** Completion of BRAIN-008 P2 and P3 — v2 universe and data manifests

## Summary

Prerequisites P2 and P3 from the preregistered v2 specification (`configs/research_v2.json`) have been delivered:

- **P2 (v2 universe manifest):** `research/universe_manifest_v2.json` — built from the in-window market-cap snapshot (retrieved 2026-10-19T18:47:56Z, within the pinned window 2026-10-19T16:52:00Z → 2026-10-26T16:52:00Z). All 20 candidates validated (Binance spot + 26,280 hourly candles) or excluded with reason.
- **P3 (v2 data manifest):** `research/data_manifest_v2.json` — per-asset provenance, coverage, content hashes for 18 validated assets; datasets stored under `research/data/candles_v2/` as canonical hourly CSV.

## Evidence

| Artifact | Manifest Hash | Status |
|---|---|---|
| `research/universe_manifest_v2.json` | `4e927e522eb18434459547602cc96201fa6e7c15b02010f9e7366270e5ad3f88` | P2 DELIVERED |
| `research/data_manifest_v2.json` | `9f64d8d140c0ccc2f521296ec86d320e29b665b622034cbee8e8f878a3d6924e` | P3 DELIVERED |

## Validation Summary (from universe_manifest_v2.json)

- **Candidate count:** 20 (top 20 by market cap after exclusions)
- **Validated (spot + history):** 18
- **Excluded after validation:** 2 (HYPEUSDT — insufficient hourly history: 607 candles; XMRUSDT — Binance spot unavailable)
- **Excluded by rule:** 12 (stablecoins, exchange tokens)

## Snapshot Identity (bound to both manifests)

```json
{
  "protocol_version": "v2",
  "universe_version": "v2",
  "specification_hash": "49fb08142f482e8c098ce096b876e3e12bd1644aa31b8ee6849d283ac1380721",
  "market_cap_source_endpoint": "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc&per_page=100&page=1",
  "market_cap_source_retrieval_timestamp_utc": "2026-10-19T18:47:56Z",
  "code_hash": "2efd3b18fe3f42f42fbd97cce5825d2cfccc6e463a56c1fb8d25d891ab9c35b2",
  "data_manifest_hash": "9f64d8d140c0ccc2f521296ec86d320e29b665b622034cbee8e8f878a3d6924e"
}
```

## What Was Not Done (by design, per authorization block)

- No v2 candidate manifest created (`candidate_manifest.status = NOT_CREATED`)
- No v2 grid run, campaign, or backtest executed
- No confirmatory-window candle read (`confirmatory_window_status = NOT_STARTED`)
- No v1 artifact modified (v1 universe, shards, ledger, holdout records are byte-unchanged)
- The v2 specification itself remains immutable; its `prerequisites.P2/P3.status` still reads `OUTSTANDING` — this is correct, as the spec records its own scope at freeze time and is not rewritten by implementation artifacts.

## Next Steps (require separate session/authorization)

Per `configs/research_v2.json` → `authorization.next_session_authorization`:

> A later session may implement the v2 candidate freeze and subsequent steps only after P2 and P3 are committed and hash-bound. That session must:
> 1. Freeze the v2 candidate manifest (at most one candidate per asset, selected under the unchanged v1 selection block)
> 2. Record the candidate freeze timestamp
> 3. Only then may the v2 confirmatory window (≥ 2,160 hours / 90 days) begin

The v2 confirmatory window starts after `v2_candidate_freeze_timestamp_utc` and requires a fresh, unexposed 90-day window (per `holdout.v2_confirmatory_window`). The v1 holdout (`EXPOSED_OR_UNKNOWN`) is never reused.

## Verification

Run the offline verifier (read-only, no provider calls):

```bash
python3 scripts/verify_research_v2_spec.py
```

Note: The verifier reports P2/P3 as OUTSTANDING because it checks the *specification's own frozen fields*, not the implementation artifacts. The manifests themselves carry `prerequisite_status.P2/P3 = DELIVERED_BY_THIS_ARTIFACT`.

## Known Issue (pre-existing, not introduced here)

The verifier flags: `superseded artifact research/candidate_manifest_v2.json does not match its recorded sha256`. This is a pre-existing hash mismatch in the v2 spec's `supersedes.candidate_manifest_v2_sha256` vs the actual file. It does not affect P2/P3 delivery or the v2 universe/data manifests.

---

**Handoff complete.** The v2 universe and data manifests are frozen, hash-bound, and ready for the next authorized session.