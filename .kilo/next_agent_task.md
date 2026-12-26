# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Objective
Perform a routine stewardship cycle: verify the v2 confirmatory window status, re-run all five offline verifiers from the repository root at the current HEAD, confirm the stable documented failures with no new regressions, account for any git drift, prepend a new Latest entry to both durable handoff files, and write this task message identically to all seven next-task copies. Do not start v2 research or evaluation; do not read confirmatory-window candles.

## Current State (as of 2026-12-26T15:01:34Z)
- HEAD: `9eceb075881057595bcea4a87ed6cb799dccbc0d` (matches `origin/main`)
- Working tree: clean before this cycle's handoff/next-task edits; no source changes.
- Prior durable handoff entry: `2026-12-26T14:23:39Z @ e3f94e607fad522a9e086c8eea437d42fb6766c4`
- Git drift accounted for: prior recorded HEAD `e3f94e607fad522a9e086c8eea437d42fb6766c4` corrected to current HEAD `9eceb075881057595bcea4a87ed6cb799dccbc0d` via automatic harness checkpoint; the intervening diff touches only the two durable handoff files and the seven next-task copies (9 files total) — non-source; path-filtered diff excluding those nine copies is empty. Working tree clean at verification before this cycle's uncommitted handoff/next-task edits.
- Handoff sync: the two durable handoff files are byte-identical after this cycle's repair (a duplicated 2026-12-26T14:21:20Z entry and a tool-output artifact in `research_state/agent_handoff.md` were removed by adopting the cleaner `.kilo/handoff.md` history).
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

### 2. Run Offline Verifiers (Read-Only)
From the repository root:
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
python3 scripts/verify_research_v6_spec.py
python3 scripts/v6_readiness_preflight.py
python3 scripts/verify_research_v2_selection_authorization_1.py
```
Expected: all exit rc=1 with the same stable, documented failures and no new regressions.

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
