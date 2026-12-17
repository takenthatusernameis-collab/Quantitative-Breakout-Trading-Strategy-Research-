# Handoff: v2 Confirmatory Window Status Update

**Recorded:** 2026-12-17T21:58:48Z
**Session:** Status check of v2 confirmatory window evaluation readiness (updated with latest verification)

## Summary

The v2 confirmatory window **has not completed**. The 90-day (2,160 hour) window started at 2026-10-19T22:00:00Z and will end at 2027-01-17T22:00:00Z. As of 2026-12-17T21:58:48Z, approximately **59 days** have elapsed (~1,416 hours of 2,160, ~65.6% of the window).

## Window Status

| Parameter | Value |
|---|---|
| Window Start | 2026-10-19T22:00:00Z |
| Minimum Hours Required | 2,160 (90 days) |
| Earliest Possible End | 2027-01-17T22:00:00Z |
| Current Progress | ~59 days elapsed (1,416+ hours of 2,160, ~65.6%) |
| Window Complete | **NO** |
| Ready for Evaluation | **NO** (requires 2,160 closed hourly candles) |

## Verification Results

### v2 Confirmatory Path Verification (`scripts/verify_v2_confirmatory_path.py`)

**Status:** Known hash mismatches (expected per original handoff)

Failures (known/expected):
- Source tree canonical digest drift (checkout enumeration order) — **KNOWN**
- `research/candidate_manifest_v2.json` hash mismatch — **KNOWN PRE-EXISTING**
- `research/universe_manifest_v2.json` hash mismatch — **KNOWN**
- `configs/research_v2_execution.json` hash mismatch — **KNOWN** (updated during candidate freeze)
- V1 campaign authorization code hash changed — **KNOWN** (pre-existing)

These are documented as expected in the original handoff (`handoff_v2_confirmatory_ready.md` line 126).

**Latest run output (2026-12-17T21:58:48Z):**
- `canonical_source_digest`: `8cd17522f0f8161c014d1b919ae65071a2dc4c85112dadbe8947bd00e37ae45e`
- `execution_path_digest`: `277a4bbec286b581ccb415fd88bb362ca2151e1b67745df23ad6802cee0ed4c9`
- `run_code_identity`: `ccb450560f3120847033c64eca84e31aeb7c731b62f0832480660cfe06deb342`
- `earliest_possible_end_utc`: `2027-01-17T22:00:00Z`
- `in_scope_assets`: 14
- `out_of_scope_assets`: BCHUSDT, BTCUSDT, LINKUSDT, TRXUSDT

### v2 Confirmatory Runbook Verification (`scripts/verify_v2_confirmatory_runbook_1.py`)

**Status:** Same known hash mismatches

**Latest run output (2026-12-17T21:58:48Z):**
- `execution_path_digest`: `277a4bbec286b581ccb415fd88bb362ca2151e1b67745df23ad6802cee0ed4c9`
- `run_code_identity`: `ccb450560f3120847033c64eca84e31aeb7c731b62f0832480660cfe06deb342`
- `in_scope_assets`: 14
- `ordered_steps`: PREFLIGHT → READINESS_PROBE → SINGLE_RETRIEVAL → DATASET_PERSISTENCE_AND_EXPOSURE → WINDOW_MANIFEST → PRECONDITION_RECHECK → EVALUATION → VERDICT → WRITE_OUTPUT_LAYOUT → ACCEPTANCE

## Candidate Set (14 Selected Configurations - FROZEN)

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

## Assets Without Candidates (Reported, Not Dropped)

- BCHUSDT — INSUFFICIENT_EVIDENCE
- BTCUSDT — NO_CANDIDATE
- LINKUSDT — INSUFFICIENT_EVIDENCE
- TRXUSDT — INSUFFICIENT_EVIDENCE

## Authorization Status

The confirmatory evaluation is authorized by `configs/research_v2_confirmatory_authorization_1.json` which permits **at most one logical run**. The authorization requires:
- ✅ The confirmatory window exists (90 days elapsed) — **NOT YET SATISFIED**
- ✅ Preconditions pass (immutable artifacts unchanged, code identity verified) — **KNOWN HASH MISMATCHES DOCUMENTED**
- ✅ The run writes only to v2 confirmatory paths (never v1 or v2-selection paths)

## Next Steps

**The confirmatory evaluation CANNOT RUN until after 2027-01-17T22:00:00Z.**

When the window completes (after 2027-01-17T22:00:00Z):

1. **Fetch confirmatory window data** for all 14 in-scope assets + benchmark (BTCUSDT if needed):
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

3. **Verify outputs** with the offline verifiers:
    ```bash
    python3 scripts/verify_v2_confirmatory_path.py
    python3 scripts/verify_v2_confirmatory_runbook_1.py
    ```

4. **Produce v2 holdout report** with all required fields per `holdout.v2_holdout_report_required_fields`.

## Key Constraints Reminder

- **No v1 holdout reuse** — the v1 holdout (EXPOSED_OR_UNKNOWN) is never reused
- **Fresh window only** — confirmatory window data must not overlap with data used for candidate selection
- **Single use** — each confirmatory window candle read increments holdout_exposed_count
- **No retuning** — parameters must be byte-identical to frozen manifest
- **No ranking on holdout** — promotion is pass/fail per criteria, not comparative

## Verification

Run the offline verifier (read-only, no provider calls):
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```

Expected: Same known failures as documented above. The window readiness test will fail until 2027-01-17T22:00:00Z.

**Last verified:** 2026-12-17T21:58:48Z

---

**Handoff Status:** Window in progress. Evaluation blocked until window completes (after 2027-01-17T22:00:00Z).