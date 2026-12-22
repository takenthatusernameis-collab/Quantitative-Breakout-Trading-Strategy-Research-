# Next Agent Task

Routine stewardship cycle. Execute at HEAD 09e581925fd151e5ae3e1ddd9adc1d965868a48b (2026-12-22T23:07:11Z).

1. Verify the git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status --short`) and account for any drift from the prior recorded HEAD `9f8a1f201d78be4fdd1e89e50f508e51e18d88a3`; the intervening commit `09e581925fd151e5ae3e1ddd9adc1d965868a48b` is a non-source harness checkpoint that swept in the prior handoff/next-task refresh.
2. Re-run the five offline verifiers, expecting stable documented failures with rc=1 and no new regressions:
   - scripts/verify_v2_confirmatory_path.py — rc=1, 8 known hash-binding failures (canonical source digest `8cd17522f0f8161c014d1b919ae65071a2dc4c85112dadbe8947bd00e37ae45e`; recorded hashed-set digest `3e8e4169522d962c004a9e649ea8c978e08f52f4d6102bb68737f7d4180ba0ff`)
   - scripts/verify_v2_confirmatory_runbook_1.py — rc=1, 5 known hash-binding failures
   - scripts/verify_research_v6_spec.py — rc=1, 4 documented blockers (spec hash `4a07911a1e0a79e0489e0ff638526ffeef2f2d217696e80308c77b440dbeac9c` unchanged)
   - scripts/v6_readiness_preflight.py — rc=1, evaluation_eligible=false, blocker_count=6
   - scripts/verify_research_v2_selection_authorization_1.py — rc=1, 6 failures (authorized value of record retained: `13172b2e87ab5b5a8e7462c11ee31d9c1fc489f1a5350635a2f7743f7f6c00b3`)
3. Prepend a new "Latest" entry to `research_state/agent_handoff.md` and mirror it identically in `.kilo/handoff.md`.
4. Write this initial task message identically to all six next-task copies: `.kilo/next_task.md`, `.kilo/next_agent_task.md`, `NEXT_TASK.md`, `NEXT_AGENT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`.
5. Do not commit.

Constraints: BRAIN-001 RESOLVED_VERIFIED — no v2 research work authorized, only stewardship monitoring. v2 confirmatory window in progress; earliest end 2027-01-17T22:00:00Z; evaluation target 2027-01-20T02:00:00Z. No confirmatory artifacts exist. No candle reads, no code changes.
