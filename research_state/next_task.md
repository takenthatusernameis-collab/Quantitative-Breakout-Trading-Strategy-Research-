# Next Agent Task

Routine stewardship cycle. Execute at HEAD c445f67f712e0d251726048048b87953c99fbb58 (2026-12-22T22:16:07Z).

1. Re-run the five offline verifiers (expect stable documented failures, rc=1 each):
   - scripts/verify_v2_confirmatory_path.py
   - scripts/verify_v2_confirmatory_runbook_1.py
   - scripts/verify_research_v6_spec.py
   - scripts/v6_readiness_preflight.py
   - scripts/verify_research_v2_selection_authorization_1.py
2. Account for HEAD drift vs prior recorded HEAD (non-source checkpoint if any).
3. Prepend a new "Latest" entry to research_state/agent_handoff.md and .kilo/handoff.md.
4. Write this initial task message identically to all six next-task copies:
   .kilo/next_task.md, .kilo/next_agent_task.md, NEXT_TASK.md, NEXT_AGENT_TASK.md, research_state/next_task.md, research_state/next_agent_task.md
5. Do not commit.

Constraints: BRAIN-001 RESOLVED_VERIFIED — no v2 research work authorized, only stewardship monitoring. v2 confirmatory window in progress; earliest end 2027-01-17T22:00:00Z.
