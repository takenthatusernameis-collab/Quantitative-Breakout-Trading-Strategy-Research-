# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Objective
Perform a stewardship cycle to verify the v2 confirmatory window status, run offline verifiers, account for any git drift, and update the handoff. The confirmatory window is still in progress and will not be ready for evaluation until after 2027-01-17T22:00:00Z.

## Current State (as of 2026-12-09T15:48:44Z)
- **HEAD**: `6a950e51806e50a896650782a86055469430c270` (matches remote)
- **Working tree**: Clean
- **v2 confirmatory window**: In progress (~57% complete, ~1,232/2,160 hours)
- **Earliest end**: 2027-01-17T22:00:00Z (~38 days remaining)
- **Evaluation target**: 2027-01-20T02:00:00Z
- **BRAIN-001**: RESOLVED_VERIFIED
- **No v2 research work authorized**

## Required Actions

### 1. Verify Git State
```bash
git rev-parse HEAD
git ls-remote origin main
git status
```
Confirm HEAD matches remote and working tree is clean. Account for any drift delta in the handoff.

### 2. Run Offline Verifiers (Read-Only)
```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
python3 scripts/verify_research_v6_spec.py
python3 scripts/v6_readiness_preflight.py
python3 scripts/verify_research_v2_selection_authorization_1.py
```
Expected: All rc=1 with stable documented failures (known hash mismatches due to checkout enumeration order, pre-existing v1 artifact hash changes). No new failures should appear.

### 3. Update Handoff
Append a new entry to `research_state/agent_handoff.md` with:
- Timestamp and HEAD
- Drift delta (if any)
- Verifier results (confirming stable documented failures)
- Window status (progress, days remaining)
- BRAIN-001 status
- Authorization status

### 4. No New Commits
The stewardship cycle is read-only. Do not create new commits unless explicitly required.

## Next Task After This
Another stewardship cycle. The confirmatory evaluation task (`reports/task_v2_confirmatory_evaluation_next_agent.md`) remains blocked until after 2027-01-17T22:00:00Z.

## Key Reference Files
- `reports/handoff_v2_confirmatory_ready.md` — Full confirmatory window definition
- `reports/handoff_v2_confirmatory_window_status.md` — Latest window status details
- `reports/task_v2_confirmatory_evaluation_next_agent.md` — Blocked evaluation task
- `configs/research_v2_confirmatory_authorization_1.json` — Single-run authorization
- `research/v2_selected_configurations_manifest.json` — 14 frozen candidates

---
**This task is a routine stewardship cycle. The confirmatory window is not yet complete.**