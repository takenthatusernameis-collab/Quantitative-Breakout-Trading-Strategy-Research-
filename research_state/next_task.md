# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Objective
Perform a routine stewardship cycle: verify the v2 confirmatory window status, re-run all five offline verifiers from the repository root at the current HEAD, confirm the stable documented failures with no new regressions, account for any git drift, prepend a new Latest entry to both durable handoff files, and write this task message identically to all seven next-task copies. Do not start v2 research or evaluation; do not read confirmatory-window candles.

## Current State (as of 2026-12-26T09:24:23Z)
- HEAD: `4fa3debcbaba5490527f2a530be4eb5c7ea0fe25` (matches `origin/main`)
- Working tree: contains only the prior cycle's intended uncommitted handoff/next-task updates (or is clean if an automatic harness checkpoint swept them into HEAD); no source changes. If the tree is dirty, confirm the modifications are limited to the two handoff files and the seven next-task copies; if HEAD has advanced past `4fa3debcbaba5490527f2a530be4eb5c7ea0fe25`, account for the additional non-source checkpoint drift.
- Drift delta accounted for: prior recorded HEAD `447eb5a74237d848001651f9f5f6a5f54b70caca` (latest handoff entry, 2026-12-26T09:19:10Z) corrected to current HEAD `4fa3debcbaba5490527f2a530be4eb5c7ea0fe25` (`git rev-parse HEAD` == `git ls-remote origin main` == `4fa3debcbaba5490527f2a530be4eb5c7ea0fe25`); intervening diff `447eb5a71..4fa3debcb` touched 9 files — the two durable handoff files and the seven next-task copies — via automatic harness checkpoint commit `4fa3debcbaba5490527f2a530be4eb5c7ea0fe25`, sweeping in the prior cycle's handoff/next-task updates; path-filtered diff excluding those nine files is empty — no source code changes. Working tree clean at verification before this cycle's uncommitted handoff/next-task edits.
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
Confirm HEAD matches remote. The working tree is expected to contain only the prior cycle's intended uncommitted handoff/next-task updates (or be clean if an automatic harness checkpoint swept them into HEAD). Verify no source/config modifications; account for any drift delta in the handoff. Intervening commits should be non-source handoff/next-task copies only.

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

### 3. Update Handoff
Prepend a new `## Latest — <timestamp>Z @ <head>` entry to both `.kilo/handoff.md` and `research_state/agent_handoff.md` with:
- timestamp, HEAD, and drift delta (prior recorded HEAD corrected to the current HEAD)
- verifier results confirming the stable documented failures
- window status (earliest end, evaluation target, no confirmatory artifacts, zero holdout reads)
- BRAIN-001 status and prompt-review status
- sync status of all seven next-task copies, including their sha256
- note that no commit was made and changes are left uncommitted

Keep the prior cycle entry `2026-12-26T09:24:23Z @ 4fa3debcbaba5490527f2a530be4eb5c7ea0fe25` as the second-newest entry; the new entry must be prepended above it.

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
