# Next Agent Task — Stewardship Cycle

Run the five offline verifiers from repo root:
  python3 scripts/verify_v2_confirmatory_path.py
  python3 scripts/verify_v2_confirmatory_runbook_1.py
  python3 scripts/verify_research_v6_spec.py
  python3 scripts/v6_readiness_preflight.py
  python3 scripts/verify_research_v2_selection_authorization_1.py

Confirm all exit rc=1, signatures stable, fresh failure sets JSON-identical to committed research_state/stewardship_20261231 JSONs (no new regressions). Keep both durable handoff files (.kilo/handoff.md and research_state/agent_handoff.md) byte-identical. Refresh next-task copies with this message. No code changes. No agent commit (harness checkpoint may advance HEAD).

Context: v2 confirmatory window ends 2027-01-17T22:00:00Z; evaluation target 2027-01-20T02:00:00Z; no confirmatory artifacts exist; BRAIN-001 RESOLVED_VERIFIED; no v2 research work authorized.
