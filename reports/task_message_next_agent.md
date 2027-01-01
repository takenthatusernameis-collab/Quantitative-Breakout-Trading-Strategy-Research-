# Initial Task Message for Next Agent

**Task:** Re-check v2 confirmatory window readiness on/after 2027-01-17T22:00:00Z.

When the window completes:
1. Run `python3 scripts/verify_v2_confirmatory_path.py` and `python3 scripts/verify_v2_confirmatory_runbook_1.py`.
2. If window reports complete, fetch confirmatory window data for all 14 in-scope assets (2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z, 1h closed candles) via `src/breakout_research/data/fetcher.DataFetcher`.
3. Run confirmatory evaluation using `v2_confirmatory.runner.run_confirmatory`.
4. Produce v2 holdout report per required fields.
5. Update handoff with results.

Until then, no evaluation; do not expose holdout candles prematurely.
