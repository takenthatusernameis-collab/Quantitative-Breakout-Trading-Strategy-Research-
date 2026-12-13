# Next Agent Task: Stewardship Cycle

## Objective
Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)
- **HEAD: `e3e760a579f5184d4a031464b47c8f7e99c15df9` (matches origin/main; working tree clean at verification) — stewardship cycle completed at 2026-12-13T07:14:49Z; drift delta accounted for (prior recorded HEAD `ae1e6d23d15c68839e1328c73b5b82861adb8121` corrected; intervening commits `cda23bd56` (`chore(kilo): checkpoint agent session`, handoff/next-task copies only) and `e3e760a57` (`chore: capture completed workflow run diagnostics`, `research_state/workflow_run_diagnostics.jsonl` +1 line only) — no source change)**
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

- HEAD `e3e760a579f5184d4a031464b47c8f7e99c15df9` matches origin/main; working tree clean at verification. Drift delta accounted for: prior recorded HEAD `ae1e6d23d15c68839e1328c73b5b82861adb8121` was stale; corrected to `e3e760a579f5184d4a031464b47c8f7e99c15df9` (matches remote; `git rev-parse HEAD` == `git ls-remote origin main` == `e3e760a579f5184d4a031464b47c8f7e99c15df9`); working tree clean at verification. Intervening commits `cda23bd56` (`chore(kilo): checkpoint agent session`) touched only `.kilo/handoff.md`, `.kilo/next_agent_task.md`, `.kilo/next_task.md`, `NEXT_TASK.md`, `research_state/agent_handoff.md`, `research_state/next_agent_task.md`, `research_state/next_task.md`, and `e3e760a57` (`chore: capture completed workflow run diagnostics`) touched only `research_state/workflow_run_diagnostics.jsonl` (+1 line) — no source change (verified via `git diff --stat ae1e6d23d15c68839e1328c73b5b82861adb8121..e3e760a579f5184d4a031464b47c8f7e99c15df9`).
- All five offline verifiers return rc=1 with stable, documented failures (no new regressions): verify_v2_confirmatory_path.py known hash mismatches (recorded `3e8e4169522d962c004a9e649ea8c978e08f52f4d6102bb68737f7d4180ba0ff`, recomputed `8cd17522f0f8161c014d1b919ae65071a2dc4c85112dadbe8947bd00e37ae45e`; candidate_manifest_v2.json, universe_manifest_v2.json, execution path digest `277a4bbec286b581ccb415fd88bb362ca2151e1b67745df23ad6802cee0ed4c9`, v1 campaign code hash changed); verify_v2_confirmatory_runbook_1.py known hash mismatches (candidate_manifest_v2.json, universe_manifest_v2.json; runbook does not bind live hashed-set digest / composite run identity); verify_research_v6_spec.py 4 documented blockers (v2 universe identity manifest hash/file sha256, hashed-set canonical digest, authorized ordered code hash); v6_readiness_preflight.py evaluation_eligible=false (blocker_count=6: confirmatory scope contract, retrieval contract, confirmatory runner, selected configurations manifest, confirmatory authorization, confirmatory benchmark); verify_research_v2_selection_authorization_1.py authorized value of record retained (`13172b2e87ab5b5a8e7462c11ee31d9c1fc489f1a5350635a2f7743f7f6c00b3`; execution-path check also reports `No module named 'numpy'` in this environment).
- v2 confirmatory window is in progress; earliest end `2027-01-17T22:00:00Z` (~36 days remaining); evaluation target `2027-01-20T02:00:00Z` (~38 days remaining).
- BRAIN-001: RESOLVED_VERIFIED. No v2 research work authorized.

Your task is to run the next stewardship cycle: verify git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status`), account for any drift delta vs. HEAD `e3e760a579f5184d4a031464b47c8f7e99c15df9`, run the five offline verifiers listed above, confirm the expected stable failures (all rc=1), prepend a new handoff entry to `research_state/agent_handoff.md` (and `.kilo/handoff.md`), update all next-task copies, and write the initial task message for the following agent. Do not commit — stewardship updates are handoff-only. No evaluation may occur before the confirmatory window completes, and no candles may be read.
