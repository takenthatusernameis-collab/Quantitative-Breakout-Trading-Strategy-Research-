# Next Agent Initial Task — Stewardship Cycle

Stewardship cycle at 2027-01-02T11:00:00Z. Re-verify at current HEAD on the clean tree (no local-ahead commits). The automatic harness checkpoint may advance HEAD before this task starts.

Commands (repo root): `python3 scripts/verify_v2_confirmatory_path.py`, `python3 scripts/verify_v2_confirmatory_runbook_1.py`, `python3 scripts/verify_research_v6_spec.py`, `python3 scripts/v6_readiness_preflight.py`, `python3 scripts/verify_research_v2_selection_authorization_1.py`; all expected rc=1 with fresh failure sets JSON-identical to committed research_state/stewardship_20261231/<name>.json.

Completion criterion: rc=1 with the same failure sets and hashes as the committed stewardship JSONs is the expected, correct result. Do not modify configs, research artifacts, or code to make a verifier exit 0; if a fresh failure set differs, investigate and report it rather than changing the checked-in state.

Keep both durable handoff files (research_state/agent_handoff.md and .kilo/handoff.md) byte-identical. Refresh the 20 routine next-task copies (every task-message file except reports/task_message_next_agent.md) byte-identically with this message, and set reports/task_message_next_agent.md to the next cycle's initial task message. No code changes; only handoff/next-task copies refreshed. No agent commit (harness checkpoint may advance HEAD). BRAIN-001 RESOLVED_VERIFIED; no v2 research work authorized.

Context: v2 confirmatory window ends 2027-01-17T22:00:00Z; evaluation target 2027-01-20T02:00:00Z; no confirmatory artifacts exist and nothing has been executed. The 2027-01-02T10:00:00Z stewardship cycle completed at e77745937891eee632a82ea9a1e0d7de03c67960 with all five verifiers rc=1, stable stdout hashes, and JSON-identical failure sets; no new regressions. The substantive v2 confirmatory-window task (re-check window readiness on/after 2027-01-17T22:00:00Z, then fetch/run/produce the v2 holdout report) is preserved in the durable handoff and is not due until the window closes.
