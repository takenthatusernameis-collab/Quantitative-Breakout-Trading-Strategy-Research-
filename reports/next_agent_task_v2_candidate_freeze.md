# Task for Next Agent: v2 Candidate Freeze and Campaign Authorization

## Context

Prerequisites P2 and P3 from the preregistered v2 specification (`configs/research_v2.json`) are complete:

- ✅ **P2**: `research/universe_manifest_v2.json` — v2 universe built from in-window snapshot (2026-10-19T18:47:56Z), 20 candidates, 18 validated
- ✅ **P3**: `research/data_manifest_v2.json` — per-asset candle datasets (26,280 hourly candles each) under `research/data/candles_v2/`

Both manifests are hash-bound, carry matching `snapshot_identity`, and record `prerequisite_status.P2/P3 = DELIVERED_BY_THIS_ARTIFACT`.

## Your Task

Implement the **v2 candidate freeze** and **v2 campaign authorization** as the next authorized session, per:

- `configs/research_v2.json` → `authorization.next_session_authorization`
- `configs/research_v2.json` → `holdout.candidate_freeze_rule`
- `configs/research_v2.json` → `holdout.promotion_rule`

### Required Deliverables

1. **v2 Candidate Manifest** (`configs/research_v2_candidate_freeze.json` or similar)
   - At most one candidate per asset (18 validated assets)
   - Selected under the unchanged v1 selection block (inherited in v2 spec)
   - Frozen and hash-bound before any confirmatory-window candle is read
   - Records `v2_candidate_freeze_timestamp_utc`

2. **Campaign Authorization Update**
   - Record the candidate freeze in `research_state/campaign_authorization.json` (or v2 equivalent)
   - Bind to the v2 specification hash and code hash
   - Authorize the v2 grid run (2,304 configurations × 18 assets)

3. **Evidence Artifacts**
   - Selection rehearsal / authorization report (cf. `scripts/v2_selection_rehearsal.py`, `scripts/run_v2_selection.py`)
   - Updated `research_state/continuous_universe_state.json` if applicable

### Constraints (from v2 spec)

- **Do not** read any confirmatory-window candle (window starts after candidate freeze, needs ≥ 2,160 hours / 90 days)
- **Do not** reuse the v1 holdout (`EXPOSED_OR_UNKNOWN`)
- **Do not** modify v1 artifacts (universe, shards, ledger, holdout records, candidate manifests)
- **Do not** run the confirmatory-window evaluation in this session
- Selection must use the frozen v2 universe manifest and v2 data manifest only

### Validation Assets (from universe_manifest_v2.json)

| Rank | Symbol | Status |
|---|---|---|
| 1 | BTCUSDT | validated |
| 2 | ETHUSDT | validated |
| 3 | BNBUSDT | validated |
| 4 | XRPUSDT | validated |
| 5 | SOLUSDT | validated |
| 6 | TRXUSDT | validated |
| 7 | ZECUSDT | validated |
| 8 | HYPEUSDT | excluded — insufficient_hourly_history (607 candles) |
| 9 | DOGEUSDT | validated |
| 10 | XMRUSDT | excluded — binance_spot_unavailable |
| 11 | LINKUSDT | validated |
| 12 | ADAUSDT | validated |
| 13 | NEARUSDT | validated |
| 14 | XLMUSDT | validated |
| 15 | BCHUSDT | validated |
| 16 | LTCUSDT | validated |
| 17 | UNIUSDT | validated |
| 18 | AVAXUSDT | validated |
| 19 | SUIUSDT | validated |
| 20 | HBARUSDT | validated |

**18 assets eligible for candidate selection** (HYPEUSDT and XMRUSDT excluded post-validation).

### Suggested Approach

1. Run the v2 selection rehearsal to identify the top candidate per asset:
   ```bash
   python3 scripts/v2_selection_rehearsal.py
   ```

2. Build the v2 candidate freeze artifact (see `scripts/build_v2_candidate_freeze.py` if it exists, or adapt from v3/v4/v5/v6 patterns)

3. Record the freeze timestamp and hash-bind the candidate manifest

4. Update campaign authorization state

5. **Stop** — do not proceed to grid run or confirmatory window in this session

### Verification

After completion, the next verifier should confirm:
- Candidate manifest exists, hash-bound, references v2 universe/data manifest hashes
- Freeze timestamp recorded
- Campaign authorization updated for v2
- No confirmatory-window candles read
- No v1 artifacts modified

---

**Priority:** High — this unblocks the v2 campaign execution and confirmatory window.
**Authorization:** Required per `configs/research_v2.json` — this session is authorized for P2/P3 implementation only; candidate freeze requires its own recorded decision.