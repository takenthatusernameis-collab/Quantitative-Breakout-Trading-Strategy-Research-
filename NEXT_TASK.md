# Next Agent Task: Stewardship Cycle

## Initial task message for the next agent

Perform the routine stewardship cycle at HEAD `c27315763f55f9f1d9baaeb3d70250f76749d7e7`: verify the git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status`), run all five offline verifiers, confirm the stable documented failure pattern with no new regressions, update the durable handoff (`research_state/agent_handoff.md`, mirrored at `.kilo/handoff.md`) by prepending a new entry for the current HEAD and timestamp, and write this initial task message identically into all six next-task copies (`NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`, and `NEXT_AGENT_TASK.md`). Do NOT commit. At handoff, HEAD is `c27315763f55f9f1d9baaeb3d70250f76749d7e7` (matching origin/main at the time of this message; the working tree was clean at verification before this cycle's intended uncommitted handoff/next-task edits, which an automatic checkpoint commit may sweep into a new HEAD before the next agent begins, so the next agent should verify HEAD and account for any drift from `c27315763f55f9f1d9baaeb3d70250f76749d7e7` as non-source). The prior recorded HEAD was `3dea78e75e400dacbd8ecabc8e2846480635985e` (the latest handoff entry before this cycle's update, a 2026-12-20T14:27:58Z stewardship cycle entry); the intervening diff between `3dea78e75e400dacbd8ecabc8e2846480635985e` and `c27315763f55f9f1d9baaeb3d70250f76749d7e7` touched 8 files: 58 insertions(+), 36 deletions(-); all 8 are durable handoff and next-task copies swept in by automatic harness checkpoint commit; path-filtered diff excluding the eight handoff/next-task copies is empty — non-source. That checkpoint commit swept in the prior cycle's handoff/next-task updates, so the working tree was clean when this cycle began. When you begin, HEAD may have advanced to a new automatic checkpoint commit; verify HEAD and account for any drift from `c27315763f55f9f1d9baaeb3d70250f76749d7e7` as non-source.

## Objective

Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)

- **HEAD: `c27315763f55f9f1d9baaeb3d70250f76749d7e7`** (matching origin/main at the time of this message; the working tree was clean at verification before this cycle's intended uncommitted handoff/next-task edits, and an automatic checkpoint commit may sweep them into a new HEAD before the next agent begins, so any drift from `c27315763f55f9f1d9baaeb3d70250f76749d7e7` should be accounted for as non-source) — stewardship cycle completed at 2026-12-20T14:27:58Z; drift delta accounted for (prior recorded HEAD `3dea78e75e400dacbd8ecabc8e2846480635985e` corrected to `c27315763f55f9f1d9baaeb3d70250f76749d7e7` (matches remote; `git rev-parse HEAD` == `git ls-remote origin main` == `c27315763f55f9f1d9baaeb3d70250f76749d7e7`); intervening diff between `3dea78e75e400dacbd8ecabc8e2846480635985e` and `c27315763f55f9f1d9baaeb3d70250f76749d7e7` touched 8 files: 58 insertions(+), 36 deletions(-); all 8 are durable handoff/next-task copies swept in by automatic harness checkpoint commit; path-filtered diff excluding the eight handoff/next-task copies is empty — non-source); that checkpoint commit swept in the prior cycle's handoff/next-task updates, so the working tree was clean when this cycle began.
- **Latest handoff entry before this cycle's update**: 2026-12-20T14:21:52Z @ `3dea78e75e400dacbd8ecabc8e2846480635985e` (previous stewardship cycle; all five verifiers rc=1 stable with known failure counts 8/5/4/blocker_count=6/6; no v2 research authorized). This cycle's new entry (2026-12-20T14:27:58Z @ `c27315763f55f9f1d9baaeb3d70250f76749d7e7`) is prepended to the handoff and mirrored at `.kilo/handoff.md`; automatic harness checkpoint commits may sweep this cycle's uncommitted edits into a new HEAD; account for that drift as non-source (handoff/next-task copies only or workflow diagnostics) if it occurs.
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z` (~27 days remaining as of 2026-12-20T14:27:58Z); evaluation target `2027-01-20T02:00:00Z` (~31 days remaining). No confirmatory artifacts exist (empty artifact list); nothing has been executed.
- **BRAIN-001**: RESOLVED_VERIFIED. No v2 research work authorized — only stewardship monitoring permitted.

## Required Actions

1. Verify git state: `git rev-parse HEAD`, `git ls-remote origin main`, `git status`. If HEAD differs from the recorded HEAD above, account for the drift delta with `git diff --stat <prior-recorded-HEAD>..<current-HEAD>` and confirm whether intervening commits touched only handoff/next-task copies (or non-source diagnostics). For this cycle the prior recorded HEAD is `3dea78e75e400dacbd8ecabc8e2846480635985e` and current HEAD `c27315763f55f9f1d9baaeb3d70250f76749d7e7` is a non-source checkpoint sweep (8 files: 58 insertions(+), 36 deletions(-); all 8 are durable handoff/next-task copies swept in by automatic harness checkpoint commit; path-filtered diff excluding the handoff/next-task copies is empty — non-source).
2. Run all offline verifiers: `python3 scripts/verify_v2_confirmatory_path.py`, `python3 scripts/verify_v2_confirmatory_runbook_1.py`, `python3 scripts/verify_research_v6_spec.py`, `python3 scripts/v6_readiness_preflight.py`, `python3 scripts/verify_research_v2_selection_authorization_1.py`.
3. Confirm expected stable failures (all rc=1; known failure counts: 8, 5, 4, blocker_count=6, 6 respectively; no new regressions vs. the latest handoff entry). Document the exact preflight blocker names: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.
4. Update handoff (`research_state/agent_handoff.md`) — prepend new entry; also update `.kilo/handoff.md` identically.
5. Update all next-task copies identically (`NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`, and `NEXT_AGENT_TASK.md` for completeness) with the then-current HEAD/timestamp and a clear initial task message for the following agent. Do NOT commit.

## Completion Criteria

- All five verifiers re-run and their rc values / failure counts match the stable, documented pattern.
- Handoff entry records current HEAD, drift delta, verifier results, window status, BRAIN-001 status, prompt review, and sync state.
- All next-task copies are byte-identical and carry the then-current HEAD/timestamp (the six durable next-task copies plus the two handoff files, i.e. all eight handoff/next-task copies).
- No commit made; working tree clean or limited to the intended handoff/next-task updates.

## Constraints

- No v1 holdout reuse. No evaluation before window completes. No candle reads. No code changes.

(End of file)
