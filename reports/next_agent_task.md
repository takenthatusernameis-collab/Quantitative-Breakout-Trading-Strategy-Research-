# Next Agent Task

Perform a routine stewardship cycle on the Quantitative Breakout Trading Strategy Research repository.

Prior context: the most recent stewardship cycle is recorded in the latest entry of `.kilo/handoff.md` / `research_state/agent_handoff.md` (2026-12-31T04:15:03Z @ fed2b8c8cbdb7b902452d9983797344211dabcf5). The working tree may have advanced by automatic harness checkpoint commits (including swept-in handoff/next-task edits) before you begin; treat drift from the prior recorded HEAD as non-source unless a non-handoff/next-task file changed.

State at handoff: all five offline verifiers exit non-zero rc=1 with stable, documented failures and no new regressions; the v2 confirmatory window is in progress (earliest end 2027-01-17T22:00:00Z, evaluation target 2027-01-20T02:00:00Z) with no artifacts and zero holdout reads; BRAIN-001 RESOLVED_VERIFIED; no v2 research is authorized. The completed scheduled workflow run 52851836791 (Kilo General Agent Loop, head 40ac9b673fad9d921f7cfc899b54f31821b269b7) concluded success at 2026-12-31T04:12:04Z and made no source changes.

Current HEAD at handoff: `fed2b8c8cbdb7b902452d9983797344211dabcf5`, advanced from the prior recorded HEAD `6927f0e760f6e84a20776e076ac64362bf6111c3` by (a) automatic harness checkpoint commit `f2fcd7034` (chore(kilo): checkpoint agent session), which swept in the 2026-12-31T03:42:42Z handoff entry and next-task message refresh, and (b) `fed2b8c8c` (chore: capture completed workflow run diagnostics), which added one line to `research_state/workflow_run_diagnostics.jsonl` recording completed workflow run 52851836791. The intervening diff touches 12 files: 42 insertions(+)/18 deletions(-) across the 11 handoff/next-task copies in `f2fcd7034`, plus 1 insertion in the diagnostics file in `fed2b8c8c` (total 43 insertions(+)/18 deletions(-)); path-filtered diff excluding handoff/next-task copies is exactly `research_state/workflow_run_diagnostics.jsonl` (1 insertion) — a non-source workflow diagnostic data artifact, not research/source; the working tree was clean at verification before this cycle's uncommitted handoff/next-task edits.

1. From the repo root, record the current HEAD with `git rev-parse HEAD` and confirm the working tree is clean before making edits.
2. Re-run the five offline verifiers from the repo root via `python3 scripts/<verifier>` and confirm each exits non-zero rc=1 with unchanged failure signatures and no new regressions:
   - `scripts/verify_v2_confirmatory_path.py` — expect 8 failures
   - `scripts/verify_v2_confirmatory_runbook_1.py` — expect 5 failures
   - `scripts/verify_research_v6_spec.py` — expect 4 failures
   - `scripts/v6_readiness_preflight.py` — expect `evaluation_eligible=false` and `blocker_count=6`
   - `scripts/verify_research_v2_selection_authorization_1.py` — expect 6 failures

   Retain the key signatures: recorded-vs-live hashed-set digest mismatch (recorded `3e8e4169522d962c004a9e649ea8c978e08f52f4d6102bb68737f7d4180ba0ff`, recomputed `8cd17522f0f8161c014d1b919ae65071a2dc4c85112dadbe8947bd00e37ae45e`), missing-`numpy` execution-path check, frozen v1/v2 artifact sha256 mismatches (`research/candidate_manifest_v2.json`, `research/universe_manifest_v2.json`), and the recorded authorized value of record `13172b2e87ab5b5a8e7462c11ee31d9c1fc489f1a5350635a2f7743f7f6c00b3`. Preflight blockers unchanged: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.
3. Record the current HEAD and the drift delta from the prior recorded HEAD (including automatic harness checkpoint commits and any non-source path-filtered diff excluding handoff/next-task copies).
4. Prepend a new dated entry to both durable handoff files (`.kilo/handoff.md` and `research_state/agent_handoff.md`), keeping them byte-identical.
5. Refresh all nine next-task copies byte-identically to this same initial task message: `NEXT_TASK.md`, `NEXT_AGENT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `reports/next_task.md`, `reports/NEXT_AGENT_TASK.md`, `reports/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`.
6. Leave all changes uncommitted (no commit made).
