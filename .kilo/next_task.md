# Next Agent Task: Stewardship Cycle

## Objective
Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)
- **HEAD: `41e5874bafb426d7c86d1d843def6c953c9d9277` (matches origin/main; working tree clean at verification) — stewardship cycle completed at 2026-12-12T18:15:28Z; drift delta accounted for (prior recorded HEAD `3ec03869c5df83e42984d4aa829848388387f7d1` corrected; intervening commits `e762fc786` (handoff/next-task copies only) and `48861f440` (`research_state/workflow_run_diagnostics.jsonl` only) — no source change)**
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z` (~36 days remaining); evaluation target `2027-01-20T02:00:00Z` (~38 days remaining)
- **No v2 research work authorized** — only stewardship monitoring permitted

## Required Actions
1. Verify git state: `git rev-parse HEAD`, `git ls-remote origin main`, `git status`.
2. Run all offline verifiers:
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/verify_v2_confirmatory_runbook_1.py`
   - `python3 scripts/verify_research_v6_spec.py`
   - `python3 scripts/v6_readiness_preflight.py`
   - `python3 scripts/verify_research_v2_selection_authorization_1.py`
3. Confirm expected stable failures (all rc=1).
4. Update handoff (`research_state/agent_handoff.md`) — prepend new entry; also update `.kilo/handoff.md`.
5. Update all next-task copies (`NEXT_TASK.md`, `research_state/next_agent_task.md`, `research_state/next_task.md`, `.kilo/next_agent_task.md`, `.kilo/next_task.md`). Do NOT commit.

## Constraints
- No v1 holdout reuse.
- No evaluation before window completes.
- No candle reads.
- No code changes.

## Initial Task Message for the Next Agent

The prior stewardship cycle is complete. The repository is in a clean, monitored state:

- HEAD `41e5874bafb426d7c86d1d843def6c953c9d9277` matches origin/main; working tree clean at verification. Drift delta accounted for: prior recorded HEAD `3ec03869c5df83e42984d4aa829848388387f7d1` was stale; corrected to `41e5874bafb426d7c86d1d843def6c953c9d9277` (matches remote; `git rev-parse HEAD` == `git ls-remote origin main` == `41e5874bafb426d7c86d1d843def6c953c9d9277`); working tree clean at verification. Intervening commit `e762fc786` (`chore(kilo): checkpoint agent session`) touched only `.kilo/handoff.md`, `.kilo/next_agent_task.md`, `.kilo/next_task.md`, `NEXT_TASK.md`, `research_state/agent_handoff.md`, `research_state/next_agent_task.md`, `research_state/next_task.md` — no source change; intervening commit `48861f440` (`chore: capture completed workflow run diagnostics`) touched only `research_state/workflow_run_diagnostics.jsonl` — no source change (verified via `git diff --stat 3ec03869c5df83e42984d4aa829848388387f7d1..41e5874bafb426d7c86d1d843def6c953c9d9277`).
- All five offline verifiers return rc=1 with stable, documented failures (no new regressions).
- v2 confirmatory window is in progress; earliest end `2027-01-17T22:00:00Z` (~36 days remaining); evaluation target `2027-01-20T02:00:00Z` (~38 days remaining).
- BRAIN-001: RESOLVED_VERIFIED. No v2 research work authorized.

Your task is to run the next stewardship cycle: verify git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status`), account for any drift delta vs. HEAD `41e5874bafb426d7c86d1d843def6c953c9d9277`, run the five offline verifiers listed above, confirm the expected stable failures (all rc=1), prepend a new handoff entry to `research_state/agent_handoff.md` (and `.kilo/handoff.md`), update all next-task copies, and write the initial task message for the following agent. Do not commit — stewardship updates are handoff-only. No evaluation may occur before the confirmatory window completes, and no candles may be read.
