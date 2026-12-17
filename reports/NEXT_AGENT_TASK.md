# Next Agent Task: v2 Confirmatory Window — Wait for Window Completion

## Current State (as of 2026-12-17T21:06:55Z)

**The v2 confirmatory window has NOT completed.** Do not attempt to run the evaluation.

| Parameter | Value |
|---|---|
| Window Start | 2026-10-19T22:00:00Z |
| Window End (earliest) | 2027-01-17T22:00:00Z |
| Hours Elapsed | ~1,416 of 2,160 |
| Progress | ~65.6% complete |
| Days Remaining | ~31 days |

## What the Next Agent Must Do

### 1. Verify Current Date
Before ANY work, check: `date -u`
**If current UTC is before 2027-01-17T22:00:00Z → STOP. The window is not complete.**

### 2. Run Readiness Probe (Only After Window Ends)
```python
from v2_confirmatory.window import metadata_probe, readiness

probe_result = metadata_probe([
    "ADAUSDT", "AVAXUSDT", "BNBUSDT", "DOGEUSDT",
    "ETHUSDT", "HBARUSDT", "LTCUSDT", "NEARUSDT",
    "SOLUSDT", "SUIUSDT", "UNIUSDT", "XLMUSDT",
    "XRPUSDT", "ZECUSDT", "BTCUSDT"
])

readiness_record = readiness(
    "2026-10-19T22:00:00Z",
    probe_result,
    ["ADAUSDT", "AVAXUSDT", "BNBUSDT", "DOGEUSDT",
     "ETHUSDT", "HBARUSDT", "LTCUSDT", "NEARUSDT",
     "SOLUSDT", "SUIUSDT", "UNIUSDT", "XLMUSDT",
     "XRPUSDT", "ZECUSDT"],
    2160
)
```

### 3. If Readiness Passes → Run Full Evaluation
See `reports/NEXT_AGENT_TASK_v2_confirmatory_evaluation.md` for complete steps.

## Key Constraints (Non-Negotiable)
- **No evaluation before 2027-01-17T22:00:00Z** — authorization forbids reading candles early
- **Single logical run only** — `configs/research_v2_confirmatory_authorization_1.json` permits exactly one attempt
- **No v1 holdout reuse** — fresh window only
- **No retuning** — parameters must be byte-identical to frozen manifest

## Artifacts Ready (All Hash-Verified)
- 14 frozen candidates in `research/v2_selected_configurations_manifest.json`
- Execution path: `src/v2_confirmatory/` (digest: `277a4bbec286b581ccb415fd88bb362ca2151e1b67745df23ad6802cee0ed4c9`)
- Protocol, authorization, runbook all frozen in `configs/`
- Known hash mismatches documented in `reports/handoff_v2_confirmatory_window_status.md`

## Verification Commands (Run Anytime, Read-Only)
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
```
Expected: Same known failures (source tree digest drift, pre-existing v1 artifact hashes). Window readiness test fails until 2027-01-17T22:00:00Z.

## Reference
- Status handoff: `reports/handoff_v2_confirmatory_window_status.md` (updated 2026-12-17T21:06:55Z)
- Full evaluation task: `reports/NEXT_AGENT_TASK_v2_confirmatory_evaluation.md`

---

**Bottom line:** If you're reading this before 2027-01-17T22:00:00Z, there is no work to do. The window is still accumulating candles. Return when the window completes.