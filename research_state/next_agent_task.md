Stewardship cycle at 2027-01-02T04:00:00Z @ af19bed1e577f2fde89b29550149f5cad65e6e56 — PENDING.

Follow-up to the completed 2027-01-02T03:00:00Z cycle @ f956e15760620c6fa7a76d5f9d143fb2e52658cd. Re-verify at current HEAD on the clean tree at verification start; the automatic harness checkpoint may advance HEAD before this task starts.

Commands (repo root): python3 scripts/verify_v2_confirmatory_path.py, python3 scripts/verify_v2_confirmatory_runbook_1.py, python3 scripts/verify_research_v6_spec.py, python3 scripts/v6_readiness_preflight.py, python3 scripts/verify_research_v2_selection_authorization_1.py; all expected rc=1 with stable signatures (fresh failure sets JSON-identical to committed research_state/stewardship_20261231 JSONs, no new regressions).

Completion criterion: rc=1 with the same failure sets and hashes as the committed stewardship JSONs is the expected, correct result. Do not modify configs, research artifacts, or code to make a verifier exit 0; if a fresh failure set differs, investigate and report it rather than changing the checked-in state.

Keep both durable handoff files byte-identical; refresh all 20 routine next-task copies (every task-message file except reports/task_message_next_agent.md) byte-identically with the next initial task message. No code changes; no agent commit (harness checkpoint may advance HEAD). BRAIN-001 RESOLVED_VERIFIED; no v2 research work authorized.

Context: v2 confirmatory window ends 2027-01-17T22:00:00Z (~15.8 days); evaluation target 2027-01-20T02:00:00Z (~18.0 days); no confirmatory artifacts exist and nothing has been executed. The substantive v2 confirmatory-window task remains reports/task_message_next_agent.md and is not due until the window closes.
