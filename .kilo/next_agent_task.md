# Next Agent Task — v2 Confirmatory Window Stewardship

**Recorded:** 2026-12-09T01:15:10Z
**HEAD:** 074231c2596329e1346070ec8b3f4cf86b8a4fd1 (clean, synced with origin/main)

## Current State

The v2 confirmatory window is **in progress** and will not complete until **2027-01-17T22:00:00Z** (earliest possible end). The evaluation target is 2027-01-20T02:00:00Z (~40 days remaining).

All verification scripts return expected failures (stable, documented):
- `verify_research_v6_spec.py`: rc=1, 4 documented code-hash exceptions
- `verify_v2_confirmatory_path.py`: rc=1, known hash mismatches
- `v6_readiness_preflight.py`: rc=1, evaluation_eligible=false
- `verify_research_v2_selection_authorization_1.py`: rc=1, authorized value of record retained
- `verify_v2_confirmatory_runbook_1.py`: rc=1, known hash mismatches

**BRAIN-001: RESOLVED_VERIFIED.**

No v2 research work is authorized. The stewardship cycle is complete.

## Task for Next Agent

This is a **wait/monitor task**. The confirmatory evaluation **CANNOT RUN** until after 2027-01-17T22:00:00Z.

When the window completes (after 2027-01-17T22:00:00Z), the next agent should:

1. **Fetch confirmatory window data** for all 14 in-scope assets + benchmark:
   - Use `src/breakout_research/data/fetcher.DataFetcher`
   - Window: 2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z
   - Interval: 1h, closed candles only
   - Record every read in `holdout_exposed_count`

2. **Run confirmatory evaluation** using the delivered execution path (`src/v2_confirmatory/runner.py`)

3. **Verify outputs** with offline verifiers:
   ```bash
   python3 scripts/verify_v2_confirmatory_path.py
   python3 scripts/verify_v2_confirmatory_runbook_1.py
   ```

4. **Produce v2 holdout report** with all required fields per `holdout.v2_holdout_report_required_fields`.

## Until Then

Run the verification scripts periodically to confirm stability:
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
python3 scripts/verify_research_v2_selection_authorization_1.py
python3 scripts/verify_research_v6_spec.py
python3 scripts/v6_readiness_preflight.py
```

Update `research_state/agent_handoff.md` with a new entry (drift delta, timestamp, verification results).

**No code changes, no commits, no new research work authorized.**
