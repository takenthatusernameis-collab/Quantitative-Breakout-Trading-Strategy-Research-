# Next Agent Task: v2 Confirmatory Window Evaluation

**Handoff Date:** 2026-12-10T03:57:35Z (HEAD/date refreshed; candidate/promotion content unchanged)
**Current HEAD:** `0297a29b71402ab2cbc739a7abb306e25e323004`

## Task Summary

Monitor the v2 confirmatory window and execute the confirmatory evaluation **after the window completes on 2027-01-17T22:00:00Z**.

## Current Status

- **Window Status:** IN PROGRESS (~57% complete, ~51 days elapsed of 90)
- **Window Start:** 2026-10-19T22:00:00Z
- **Earliest End:** 2027-01-17T22:00:00Z (39 days from now)
- **Evaluation Target:** 2027-01-20T02:00:00Z
- **Ready for Evaluation:** NO — requires 2,160 closed hourly candles

## Candidate Set (14 Frozen Configurations)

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

Assets without candidates (reported, not dropped): BCHUSDT, BTCUSDT, LINKUSDT, TRXUSDT

## Authorization

Confirmatory evaluation authorized by `configs/research_v2_confirmatory_authorization_1.json` — **at most one logical run** permitted. Preconditions:
- ✅ Confirmatory window exists (90 days elapsed) — **NOT YET SATISFIED**
- ✅ Preconditions pass (immutable artifacts unchanged, code identity verified) — known hash mismatches documented
- ✅ Run writes only to v2 confirmatory paths

## Required Actions (After 2027-01-17T22:00:00Z)

1. **Fetch confirmatory window data** for all 14 in-scope assets:
   - Use `src/breakout_research/data/fetcher.DataFetcher`
   - Window: 2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z
   - Interval: 1h, closed candles only
   - Record every read in `holdout_exposed_count`

2. **Run confirmatory evaluation** using the delivered execution path:
   ```python
   from v2_confirmatory.runner import run_confirmatory, default_workspace
   from breakout_research.data.fetcher import DataFetcher

   workspace = default_workspace(Path("."))
   fetcher = DataFetcher()

   def fetch_rows(symbol, start_ms, end_ms):
       return fetcher.fetch_klines(symbol, "1h", start_time=start_ms, end_time=end_ms)

   report = run_confirmatory(workspace, fetch_rows=fetch_rows)
   ```

3. **Verify outputs** with offline verifiers:
   ```bash
   python3 scripts/verify_v2_confirmatory_path.py
   python3 scripts/verify_v2_confirmatory_runbook_1.py
   ```

4. **Produce v2 holdout report** with all fields per `holdout.v2_holdout_report_required_fields`.

## Promotion Criteria (All Must Pass)

Per `configs/research_v2.json` → `holdout.promotion_rule.criteria`:
1. `net_total_return > 0` at baseline costs (1x) over confirmatory window
2. `net_total_return > 0` at 2x costs over confirmatory window
3. `closed_trades >= 30` over confirmatory window
4. Evaluated parameters byte-identical to frozen v2 candidate manifest entry

## Key Constraints

- **No v1 holdout reuse** — v1 holdout (EXPOSED_OR_UNKNOWN) never reused
- **Fresh window only** — confirmatory data must not overlap with selection data
- **Single use** — each candle read increments `holdout_exposed_count`
- **No retuning** — parameters must be byte-identical to frozen manifest
- **No ranking on holdout** — promotion is pass/fail, not comparative

## Verification Before Starting

Run the offline verifiers to confirm system state:
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```

Expected: Same known failures as documented (source tree digest drift, pre-existing v1 artifact hash mismatches). Window readiness test will fail until 2027-01-17T22:00:00Z.

## Reference Documents

- `reports/handoff_v2_confirmatory_ready.md` — Full confirmatory protocol definition
- `reports/handoff_v2_confirmatory_window_status.md` — Current window status (updated 2026-12-09T06:21:11Z)
- `research_state/agent_handoff.md` — Stewardship cycle history
- `configs/research_v2_confirmatory_protocol.json` — Frozen protocol
- `configs/research_v2_confirmatory_runbook_1.json` — Frozen runbook
- `configs/research_v2_confirmatory_authorization_1.json` — Authorization (single run)

---

**Next agent should schedule a wakeup for ~2027-01-17T22:00:00Z and execute the confirmatory evaluation when the window completes.**