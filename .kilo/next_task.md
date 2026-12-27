# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Objective
Perform a routine stewardship cycle: verify the v2 confirmatory window status, re-run all five offline verifiers from the repository root at the current HEAD, confirm the stable documented failures with no new regressions, account for any git drift, prepend a new Latest entry to both durable handoff files, and write this task message identically to all seven next-task copies. Do not start v2 research or evaluation; do not read confirmatory-window candles.

## Current State (as of 2026-12-27T08:56:15Z)
- Latest handoff entry: `2026-12-27T08:56:15Z` @ `e9302c7eef591f9a7d09cc2918d6fc1dc71ab5ed` (written by the prior cycle; read the top of `research_state/agent_handoff.md` and `.kilo/handoff.md` for the current state).
- HEAD: `e9302c7eef591f9a7d09cc2918d6fc1dc71ab5ed` (matches `origin/main`); git drift since the latest handoff entry: prior recorded HEAD `fc47e157fb1a417c6edc1aba1f0eeec709d65381` corrected to current HEAD `e9302c7eef591f9a7d09cc2918d6fc1dc71ab5ed` via intervening automatic harness checkpoint `e9302c7e` (non-source; diff `fc47e157..e9302c7e` touches exactly the nine handoff/next-task copies and nothing else, so the path-filtered diff excluding those copies is empty and there are no source changes). The seven next-task copies were stale at `2026-12-27T08:49:56Z @ fc47e157fb1a417c6edc1aba1f0eeec709d65381`; refreshed identically this cycle.
- Working tree: clean before this cycle's handoff/next-task edits; after this cycle the working tree contains only the intended handoff/next-task updates, left uncommitted per the no-commit rule. If an automatic harness checkpoint commit sweeps these into a new HEAD, account for that drift as non-source.
- Prior durable handoff entry: `2026-12-27T08:49:56Z` @ `fc47e157fb1a417c6edc1aba1f0eeec709d65381` (records the routine stewardship cycle as completed at HEAD `fc47e157fb1a417c6edc1aba1f0eeec709d65381`, with its handoff/next-task edits left uncommitted and later swept into checkpoint `e9302c7eef591f9a7d09cc2918d6fc1dc71ab5ed`).
- Prior agent task completed: the routine stewardship cycle recorded in `NEXT_TASK.md` (HEAD `fc47e157fb1a417c6edc1aba1f0eeec709d65381`, handoff entry 2026-12-27T08:49:56Z) was executed at HEAD `fc47e157fb1a417c6edc1aba1f0eeec709d65381` (matches `origin/main` at that time); its handoff/next-task edits were later swept into automatic harness checkpoint `e9302c7eef591f9a7d09cc2918d6fc1dc71ab5ed` (matches `origin/main`; non-source). All five offline verifiers were re-run from the repo root at HEAD `e9302c7eef591f9a7d09cc2918d6fc1dc71ab5ed` in this cycle, each rc=1 with the same stable documented failures and no new regressions: verify_v2_confirmatory_path.py rc=1 (8 failures), verify_v2_confirmatory_runbook_1.py rc=1 (5 failures), verify_research_v6_spec.py rc=1 (4 failures), v6_readiness_preflight.py rc=1 (`evaluation_eligible=false`, `blocker_count=6`, `holdout_reads_performed=0`), verify_research_v2_selection_authorization_1.py rc=1 (6 failures). No source changes. Working tree clean before this cycle's handoff/next-task edits.
- Git drift accounted for: prior recorded HEAD `fc47e157fb1a417c6edc1aba1f0eeec709d65381` corrected to current HEAD `e9302c7eef591f9a7d09cc2918d6fc1dc71ab5ed` (matches `origin/main`); intervening automatic harness checkpoint commit `e9302c7e` — non-source, automatic harness checkpoint that swept in the prior cycle's handoff/next-task edits (the nine handoff/next-task copies only); diff `fc47e157..e9302c7e` touches exactly those nine copies, so the path-filtered diff excluding them is empty and there are no source changes. Working tree clean at verification before this cycle's uncommitted handoff/next-task edits.
- Handoff sync: the two durable handoff files were byte-identical before this cycle's edits; after this cycle they remain byte-identical with the new Latest entry. All seven next-task copies refreshed identically this cycle.
- v2 confirmatory window: in progress (started `2026-10-19T22:00:00Z`; requires 2,160 closed hourly candles / 90 days)
- Earliest end: `2027-01-17T22:00:00Z` (~20.5 days remaining as of 2026-12-27T08:56:15Z)
- Evaluation target: `2027-01-20T02:00:00Z`
- Confirmatory artifacts: none (empty artifact list); zero holdout reads
- BRAIN-001: `RESOLVED_VERIFIED`
- No v2 research work authorized
- Verifier baseline (stable, documented, all rc=1, re-run this cycle at HEAD `e9302c7eef591f9a7d09cc2918d6fc1dc71ab5ed`): verify_v2_confirmatory_path.py rc=1 (8 failures), verify_v2_confirmatory_runbook_1.py rc=1 (5 failures), verify_research_v6_spec.py rc=1 (4 failures), v6_readiness_preflight.py rc=1 (`evaluation_eligible=false`, `blocker_count=6`, `holdout_reads_performed=0`), verify_research_v2_selection_authorization_1.py rc=1 (6 failures). canonical_source_digest recomputed `8cd17522f0f8161c014d1b919ae65071a2dc4c85112dadbe8947bd00e37ae45e`, recorded `3e8e4169522d962c004a9e649ea8c978e08f52f4d6102bb68737f7d4180ba0ff`; run_code_identity `ccb450560f3120847033c64eca84e31aeb7c731b62f0832480660cfe06deb342`; specification hash `4a07911a1e0a79e0489e0ff638526ffeef2f2d217696e80308c77b440dbeac9c`; authorized value of record `13172b2e87ab5b5a8e7462c11ee31d9c1fc489f1a5350635a2f7743f7f6c00b3`.
- Preflight blockers: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.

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
Prepend a new `## Latest — <timestamp> @ <head>` entry to both `.kilo/handoff.md` and `research_state/agent_handoff.md`, keeping the two handoff files byte-identical.

### 4. Write the Next Task Message
Write this same task message identically to all seven next-task copies:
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
