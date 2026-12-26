# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Objective
Perform a routine stewardship cycle: verify the v2 confirmatory window status, re-run all five offline verifiers from the repository root at the current HEAD, confirm the stable documented failures with no new regressions, account for any git drift, prepend a new Latest entry to both durable handoff files, and write this task message identically to all seven next-task copies. Do not start v2 research or evaluation; do not read confirmatory-window candles.

## Current State (as of 2026-12-26T17:18:25Z)
- HEAD: `a383a0c8c2130727c35a4a8a0144d2dd216b31e5` (matches `origin/main`)
- Working tree: clean before this cycle's handoff/next-task edits; no source changes. After this cycle the working tree contains only the intended handoff/next-task updates, left uncommitted per the no-commit rule.
- Prior durable handoff entry: `2026-12-26T17:13:40Z @ 1bb1ff3f3796fd661cb0aa4265f6cc71d6f1f423` (the incoming task's prior-entry reference of `2026-12-26T17:02:32Z @ 5eb53b...` was stale and is corrected here).
- Git drift accounted for: prior recorded HEAD `1bb1ff3f3796fd661cb0aa4265f6cc71d6f1f423` corrected to current HEAD `a383a0c8c2130727c35a4a8a0144d2dd216b31e5` (matches `origin/main`); intervening commit `a383a0c8c2130727c35a4a8a0144d2dd216b31e5` (automatic harness checkpoint of the prior cycle's nine handoff/next-task copies). The diff touches only the two durable handoff files and the seven next-task copies — non-source; path-filtered diff excluding the nine handoff/next-task copies is empty, no source changes.
- Handoff sync: the two durable handoff files are byte-identical after this cycle's repair.
- v2 confirmatory window: in progress (started `2026-10-19T22:00:00Z`; requires 2,160 closed hourly candles / 90 days)
- Earliest end: `2027-01-17T22:00:00Z`
- Evaluation target: `2027-01-20T02:00:00Z`
- Confirmatory artifacts: none (empty artifact list); zero holdout reads
- BRAIN-001: `RESOLVED_VERIFIED`
- No v2 research work authorized
- Verifier baseline (stable, documented, all rc=1, re-run this cycle at HEAD `a383a0c8c2130727c35a4a8a0144d2dd216b31e5`): verify_v2_confirmatory_path.py 8 failures; verify_v2_confirmatory_runbook_1.py 5; verify_research_v6_spec.py 4; v6_readiness_preflight.py blocker_count=6, evaluation_eligible=false, holdout_reads_performed=0; verify_research_v2_selection_authorization_1.py 6. canonical_source_digest recomputed `8cd17522f0f8161c014d1b919ae65071a2dc4c85112dadbe8947bd00e37ae45e`, recorded `3e8e4169522d962c004a9e649ea8c978e08f52f4d6102bb68737f7d4180ba0ff`; run_code_identity `ccb450560f3120847033c64eca84e31aeb7c731b62f0832480660cfe06deb342`; specification hash `4a07911a1e0a79e0489e0ff638526ffeef2f2d217696e80308c77b440dbeac9c`; authorized value of record `13172b2e87ab5b5a8e7462c11ee31d9c1fc489f1a5350635a2f7743f7f6c00b3`. Preflight blockers: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.

## Required Actions

### 1. Verify Git State
```bash
git rev-parse HEAD
git ls-remote origin main
git status
```

### 2. Run Offline Verifiers (Read-Only)
From the repository root:
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
python3 scripts/verify_research_v6_spec.py
python3 scripts/v6_readiness_preflight.py
python3 scripts/verify_research_v2_selection_authorization_1.py
```
Expected: all exit rc=1 with the same stable, documented failures and no new regressions (counts/digests in Current State).

### 3. Update Handoff
Prepend a new `## Latest — <timestamp>Z @ <head>` entry to both `.kilo/handoff.md` and `research_state/agent_handoff.md`, keeping the two handoff files byte-identical.

### 4. Write the Next Task Message
Write this same task message identically to all seven copies:
`NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`, `NEXT_AGENT_TASK.md`, `reports/next_agent_task.md`.

### 5. No Commit
The stewardship cycle is read-only. Do not create commits unless explicitly required.

## Constraints
- No v2 research or evaluation work is authorized until the window ends (`2027-01-17T22:00:00Z`).
- Do not read confirmatory-window candles.
- Do not modify v1/v2 artifacts or configs.
- Verifier failures are documented and stable; do not remediate them without authorization.
- No commit unless explicitly requested.

**This is a routine stewardship cycle. The confirmatory window is not yet complete.**
