# Next Agent Initial Task — Stewardship Cycle

Stewardship cycle at 2027-01-01T22:16:49Z. Re-verify at current HEAD on the clean tree (no local-ahead commits).

Commands (repo root): `python3 scripts/verify_v2_confirmatory_path.py`, `python3 scripts/verify_v2_confirmatory_runbook_1.py`, `python3 scripts/verify_research_v6_spec.py`, `python3 scripts/v6_readiness_preflight.py`, `python3 scripts/verify_research_v2_selection_authorization_1.py`; all expected rc=1 with fresh failure sets JSON-identical to committed research_state/stewardship_20261231/<name>.json.

Keep both durable handoff files (research_state/agent_handoff.md and .kilo/handoff.md) byte-identical. Refresh all next-task copies byte-identically with this message. No code changes; only handoff/next-task copies refreshed. No agent commit (harness checkpoint may advance HEAD).

Context: v2 confirmatory window ends 2027-01-17T22:00:00Z; evaluation target 2027-01-20T02:00:00Z; no confirmatory artifacts exist and nothing has been executed; BRAIN-001 RESOLVED_VERIFIED; no v2 research work authorized.
