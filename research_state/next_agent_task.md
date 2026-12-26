# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Objective
Perform a routine stewardship cycle: verify the v2 confirmatory window status, re-run all five offline verifiers from the repository root at the current HEAD, confirm the stable documented failures with no new regressions, account for any git drift, prepend a new Latest entry to both durable handoff files, and write this task message identically to all seven next-task copies. Do not start v2 research or evaluation; do not read confirmatory-window candles.

## Current State (as of 2026-12-26T13:58:40Z)
- HEAD: `5e38b63fbb8daa0ed40e7f6b3b5247f72a50dde7` (matches `origin/main`)
- Working tree: clean before this cycle's handoff/next-task edits; no source changes
- Prior cycle (2026-12-26T13:36:36Z @ `6bdce8098ff0eefa71d31496c3712045c392b912`) completed its verifier re-run, handoff prepend, and next-task message sync; all five offline verifiers re-run from repo root at HEAD `6bdce8098ff0eefa71d31496c3712045c392b912`, each rc=1 with the same stable documented failures and no new regressions: verify_v2_confirmatory_path.py rc=1 (8 failures), verify_v2_confirmatory_runbook_1.py rc=1 (5 failures), verify_research_v6_spec.py rc=1 (4 failures), v6_readiness_preflight.py rc=1 (`evaluation_eligible=false`, `blocker_count=6`, `holdout_reads_performed=0`), verify_research_v2_selection_authorization_1.py rc=1 (6 failures). No source changes. Working tree clean before this cycle's uncommitted handoff/next-task edits.
- Drift delta accounted for: prior recorded HEAD `6bdce8098ff0eefa71d31496c3712045c392b912` (durable handoff latest entry, 2026-12-26T13:36:36Z; NEXT_TASK.md recorded `6bdce8098ff0eefa71d31496c3712045c392b912`) corrected to current HEAD `5e38b63fbb8daa0ed40e7f6b3b5247f72a50dde7` (`git rev-parse HEAD` == `git ls-remote origin main` == `5e38b63fbb8daa0ed40e7f6b3b5247f72a50dde7`); intervening diff touched only the durable handoff files and the seven next-task copies via automatic harness checkpoint commit `5e38b63fbb8daa0ed40e7f6b3b5247f72a50dde7` — no source code changes. Working tree clean at verification before this cycle's uncommitted handoff/next-task edits. Automatic checkpoint `6bdce8098ff0eefa71d31496c3712045c392b912` swept in the 2026-12-26T13:36:36Z entry (superseding its "no commit" statement) while automatic checkpoint `5e38b63fbb8daa0ed40e7f6b3b5247f72a50dde7` is current HEAD.
- v2 confirmatory window: in progress (started `2026-10-19T22:00:00Z`; requires 2,160 closed hourly candles / 90 days)
- Earliest end: `2027-01-17T22:00:00Z`
- Evaluation target: `2027-01-20T02:00:00Z`
- Confirmatory artifacts: none (empty artifact list); zero holdout reads
- BRAIN-001: `RESOLVED_VERIFIED`
- No v2 research work authorized

## Required Actions

### 1. Verify Git State
```bash
git rev-parse HEAD
git ls-remote origin main
git status
```
Confirm HEAD matches remote. The working tree is expected to be clean before this cycle's handoff/next-task edits (an automatic harness checkpoint may sweep them into HEAD at any time). Verify no source/config modifications; account for any drift delta in the handoff. Intervening commits should be non-source handoff/next-task copies only.

### 2. Run Offline Verifiers (Read-Only)
From the repository root:
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
python3 scripts/verify_research_v6_spec.py
python3 scripts/v6_readiness_preflight.py
python3 scripts/verify_research_v2_selection_authorization_1.py
```
Expected: all exit rc=1 with the same stable, documented failures and no new regressions: 8 / 5 / 4 / `evaluation_eligible=false` with `blocker_count=6` and `holdout_reads_performed=0` / 6 failures respectively.

Known digests (stable as of 2026-12-26T10:26:43Z): canonical_source_digest recomputed `8cd17522f0f8161c014d1b919ae65071a2dc4c85112dadbe8947bd00e37ae45e`, recorded `3e8e4169522d962c004a9e649ea8c978e08f52f4d6102bb68737f7d4180ba0ff`; run_code_identity `ccb450560f3120847033c64eca84e31aeb7c731b62f0832480660cfe06deb342`; specification hash `4a07911a1e0a79e0489e0ff638526ffeef2f2d217696e80308c77b440dbeac9c`; authorized value of record `13172b2e87ab5b5a8e7462c11ee31d9c1fc489f1a5350635a2f7743f7f6c00b3`. Preflight blockers: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.

### 3. Update Handoff
Prepend a new `## Latest — <timestamp>Z @ <head>` entry to both `.kilo/handoff.md` and `research_state/agent_handoff.md` with:
- timestamp, HEAD, and drift delta (prior recorded HEAD corrected to the current HEAD)
- verifier results confirming the stable documented failures
- window status (earliest end, evaluation target, no confirmatory artifacts, zero holdout reads)
- BRAIN-001 status and prompt-review status
- sync status of all seven next-task copies, including their sha256
- note that no commit was made by this cycle and changes are left uncommitted, and note that automatic checkpoint `5e38b63fbb8daa0ed40e7f6b3b5247f72a50dde7` swept in the 2026-12-26T13:36:36Z entry (superseding its "no commit" statement) while automatic checkpoint `<current-HEAD>` is current HEAD

Keep the prior cycle entry `2026-12-26T13:36:36Z @ 6bdce8098ff0eefa71d31496c3712045c392b912` as the second-newest entry; the new entry must be prepended above it.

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

## Expected Outputs
- Updated `.kilo/handoff.md` and `research_state/agent_handoff.md` with a new Latest entry.
- All seven next-task copies byte-identical.
- No source changes and no commit.

## Key Reference Files
- `reports/handoff_v2_confirmatory_ready.md` — full confirmatory window definition
- `reports/handoff_v2_confirmatory_window_status.md` — latest window status details
- `research_state/agent_handoff.md` and `.kilo/handoff.md` — durable handoff
- `configs/research_v6.json` — v6 specification
- `research/v2_selected_configurations_manifest.json` — 14 frozen candidates

**This is a routine stewardship cycle. The confirmatory window is not yet complete.**
