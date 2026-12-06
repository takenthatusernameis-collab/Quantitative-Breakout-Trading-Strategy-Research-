# Handoff: v2 Candidate Manifest Frozen

**Recorded:** 2026-12-06T04:54:35Z
**Session:** Completion of BRAIN-008 P4 — v2 candidate manifest freeze

## Summary

The v2 candidate manifest has been created, frozen, and hash-bound per the authorization in `configs/research_v2.json` → `authorization.next_session_authorization`. This completes the prerequisite for starting the v2 confirmatory window.

## Delivered Artifacts

| Artifact | Hash | Status |
|---|---|---|
| `research/candidate_manifest_v2_universe.json` | `0009152e050988ab377b1dbffe55504792f53dcc9a4847eff332a9ef6e64356e` | CREATED & FROZEN |
| `research/universe_manifest_v2.json` (updated) | `2b93353f6940bbf208c2fb4a7c36e7955c98dda4c96cb8d810587a23c13cc335` | UPDATED |

## Candidate Manifest Contents

**14 candidates selected** (at most one per asset, under the unchanged v1 selection block from `configs/research_v1.json` → `selection`):

| Asset | Config ID | Selection Status |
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

**4 assets without candidates** (reported per selection rule):
- BCHUSDT — INSUFFICIENT_EVIDENCE
- BTCUSDT — NO_CANDIDATE
- LINKUSDT — INSUFFICIENT_EVIDENCE
- TRXUSDT — INSUFFICIENT_EVIDENCE

## Snapshot Identity (updated in universe_manifest_v2.json)

```json
{
  "protocol_version": "v2",
  "universe_version": "v2",
  "specification_hash": "49fb08142f482e8c098ce096b876e3e12bd1644aa31b8ee6849d283ac1380721",
  "market_cap_source_endpoint": "https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&order=market_cap_desc&per_page=100&page=1",
  "market_cap_source_retrieval_timestamp_utc": "2026-10-19T18:47:56Z",
  "code_hash": "2efd3b18fe3f42f42fbd97cce5825d2cfccc6e463a56c1fb8d25d891ab9c35b2",
  "data_manifest_hash": "9f64d8d140c0ccc2f521296ec86d320e29b665b622034cbee8e8f878a3d6924e",
  "candidate_manifest_hash": "0009152e050988ab377b1dbffe55504792f53dcc9a4847eff332a9ef6e64356e"
}
```

## Verification

All manifests are hash-consistent:

- Candidate manifest self-hash: ✓
- Universe manifest references candidate manifest hash: ✓
- Universe manifest self-hash: ✓
- Data manifest hash matches universe reference: ✓

Run the offline verifier (read-only):
```bash
python3 scripts/verify_research_v2_spec.py
```

Note: The verifier reports P2/P3 as OUTSTANDING because it checks the *specification's own frozen fields*, not the implementation artifacts. The manifests themselves carry `prerequisite_status.P2/P3 = DELIVERED_BY_THIS_ARTIFACT`.

## Next Steps (require separate session/authorization)

Per `configs/research_v2.json` → `holdout.v2_confirmatory_window`:

1. **Confirmatory window starts** after `v2_candidate_freeze_timestamp_utc` (this session's completion)
2. **Minimum 2,160 hours (90 days)** of closed hourly candles required
3. **Fresh, unexposed window** — no overlap with v1 holdout, no reuse of data used for candidate selection
4. **Promotion criteria** (all must pass):
   - net_total_return > 0 at baseline costs (1x) over confirmatory window
   - net_total_return > 0 at 2x costs over confirmatory window
   - closed_trades >= 30 over confirmatory window
   - evaluated parameters byte-identical to frozen v2 candidate manifest entry

The v2 holdout report must include all fields listed in `holdout.v2_holdout_report_required_fields`.

## Authorization Note

This session was authorized to freeze the v2 candidate manifest only. The confirmatory window evaluation requires its own recorded decision and evidence per `authorization.unblocking_condition`.

---

**Handoff complete.** The v2 candidate manifest is frozen, hash-bound, and the v2 confirmatory window may now begin in a future authorized session.