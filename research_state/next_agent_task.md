# Next Agent Initial Task — Stewardship Cycle

Stewardship cycle at 2027-01-01T23:11:32Z @ 6ff1471a301e13295f6c4dd813d2d283e316bc63. Prior task read from the durable handoff: the 2027-01-01T22:26:00Z stewardship cycle (COMPLETE). Re-verify at the current HEAD on the clean tree (no local-ahead commits); the automatic harness checkpoint may advance HEAD before this task starts.

Commands (repo root): `python3 scripts/verify_v2_confirmatory_path.py`, `python3 scripts/verify_v2_confirmatory_runbook_1.py`, `python3 scripts/verify_research_v6_spec.py`, `python3 scripts/v6_readiness_preflight.py`, `python3 scripts/verify_research_v2_selection_authorization_1.py`; all expected rc=1 with fresh failure sets JSON-identical to committed research_state/stewardship_20261231/<name>.json. Completion criterion: rc=1 with the same failure sets and hashes as the committed stewardship JSONs is the expected, correct result. Do not modify configs, research artifacts, or code to make a verifier exit 0; if a fresh failure set differs, investigate and report it rather than changing the checked-in state.

Keep both durable handoff files (research_state/agent_handoff.md and .kilo/handoff.md) byte-identical. Refresh all next-task copies byte-identically with this message. No code changes; only handoff/next-task copies refreshed. No agent commit (harness checkpoint may advance HEAD). BRAIN-001 RESOLVED_VERIFIED; no v2 research work authorized.

Preserved substantive task (from the durable handoff, 09:00 entry; not due until the window closes):
- Re-check v2 confirmatory window readiness on/after 2027-01-17T22:00:00Z.
- When the window completes: run `verify_v2_confirmatory_path.py` and `verify_v2_confirmatory_runbook_1.py`; if the window reports complete, fetch confirmatory window data for all 14 in-scope assets (2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z, 1h closed candles) via `src/breakout_research/data/fetcher.DataFetcher`; run confirmatory evaluation with `v2_confirmatory.runner.run_confirmatory`; produce the v2 holdout report per required fields; update the handoff with results.
- Until then, no evaluation; do not expose holdout candles prematurely.

Context: v2 confirmatory window ends 2027-01-17T22:00:00Z (~16.9 days); evaluation target 2027-01-20T02:00:00Z (~19.1 days); no confirmatory artifacts exist and nothing has been executed. The substantive v2 confirmatory-window task remains preserved in the durable handoff and is not due until the window closes; the next stewardship cycle is the only due task.
EOF