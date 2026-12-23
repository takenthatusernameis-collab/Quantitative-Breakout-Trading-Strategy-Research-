# Next Agent Task — Routine Stewardship Cycle

Execute one routine stewardship cycle at HEAD `014109a79216d67aa079bad6e716c32dea3e4f20` (2026-12-23T06:41:19Z):

1. Re-run all five offline verifiers:
   - scripts/verify_v2_confirmatory_path.py
   - scripts/verify_v2_confirmatory_runbook_1.py
   - scripts/verify_research_v6_spec.py
   - scripts/v6_readiness_preflight.py
   - scripts/verify_research_v2_selection_authorization_1.py
   Confirm stable, documented failures with no new regressions.

2. Re-run no code changes; prompt review = NO_PROMPT_CHANGE_JUSTIFIED unless a defect is demonstrated.

3. Prepend a new dated entry to both durable handoff files (`.kilo/handoff.md` and `research_state/agent_handoff.md`) recording this cycle (HEAD, timestamp, verifier results, BRAIN-001 status, prompt review).

4. Write this same initial task message identically to all six next-task copies: `NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`, `NEXT_AGENT_TASK.md`.

5. Leave changes uncommitted.

Constraints: BRAIN-001 RESOLVED_VERIFIED; no v2 research work authorized; v2 confirmatory window in progress (earliest end 2027-01-17T22:00:00Z). Do not commit.

Note: automatic harness checkpoint commits may advance HEAD between cycles; if the HEAD recorded above has advanced before you begin, account for the drift as a non-source workflow diagnostic (handoff/next-task copies only or checkpoint commit) and execute at the current HEAD.
