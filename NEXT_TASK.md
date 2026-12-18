# Next Agent Task: Stewardship Cycle

## Initial task message for the next agent

Perform the routine stewardship cycle: verify the git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status`), run all five offline verifiers, confirm the stable documented failure pattern with no new regressions, update the durable handoff (`research_state/agent_handoff.md`, mirrored at `.kilo/handoff.md`) by prepending a new entry for the current HEAD and timestamp, and write this initial task message identically into all six next-task copies (`NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`, and `NEXT_AGENT_TASK.md`). Do NOT commit. At handoff, HEAD is `b459c63e1a238c9b2315ba6253cf4b736554bdb2` (matching origin/main; working tree clean at verification, before this cycle's uncommitted handoff/next-task edits). The prior recorded HEAD was `12d5e0254674919c8a80b30bd51baa89200560c1` (consistent with the latest handoff entry's drift record); the intervening diff between `12d5e0254674919c8a80b30bd51baa89200560c1` and `b459c63e1a238c9b2315ba6253cf4b736554bdb2` touched only the durable handoff and next-task copies (8 files: 56 insertions(+), 24 deletions(-)); no source change (verified via `git diff --stat 12d5e0254674919c8a80b30bd51baa89200560c1..b459c63e1a238c9b2315ba6253cf4b736554bdb2`); this is an automatic harness checkpoint commit that swept in the prior cycle's uncommitted handoff entry and next-task message updates, so the working tree is clean at verification. If HEAD differs from the recorded prior HEAD, account for the drift delta with `git diff --stat <prior-recorded-HEAD>..<current-HEAD>` and confirm whether intervening commits touched only handoff/next-task copies (or non-source diagnostics). Constraints: no v1 holdout reuse, no evaluation before the v2 confirmatory window completes, no candle reads, and no code changes.

## Objective

Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)

- **HEAD: `b459c63e1a238c9b2315ba6253cf4b736554bdb2` (matches origin/main; working tree clean at verification, before this cycle's uncommitted handoff/next-task edits) — stewardship cycle completed at 2026-12-18T20:53:31Z; drift delta accounted for (prior recorded HEAD `12d5e0254674919c8a80b30bd51baa89200560c1` corrected to `b459c63e1a238c9b2315ba6253cf4b736554bdb2`; intervening diff between `12d5e0254674919c8a80b30bd51baa89200560c1` and `b459c63e1a238c9b2315ba6253cf4b736554bdb2` touched only the durable handoff and next-task copies (8 files: 56 insertions(+), 24 deletions(-)); no source change (verified via `git diff --stat 12d5e0254674919c8a80b30bd51baa89200560c1..b459c63e1a238c9b2315ba6253cf4b736554bdb2`); this is an automatic harness checkpoint commit that swept in the prior cycle's uncommitted handoff entry and next-task message updates, so the working tree is clean at verification.)**
- **Latest handoff entry**: 2026-12-18T20:46:13Z @ `12d5e0254674919c8a80b30bd51baa89200560c1` (stewardship cycle complete; all five verifiers rc=1 stable with known failure counts 8/5/4/blocker_count=6/6; no v2 research authorized). That entry's updates were swept into `b459c63e1a238c9b2315ba6253cf4b736554bdb2` by the automatic harness checkpoint commit; the next agent should expect the handoff/next-task copies to reflect the prior cycle and should account for any further checkpoint drift as non-source. Automatic harness checkpoint commits may sweep this cycle's uncommitted edits into a new HEAD; account for that drift as non-source (handoff/next-task copies only) if it occurs.
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z` (~30 days remaining as of 2026-12-18T20:53:31Z); evaluation target `2027-01-20T02:00:00Z` (~32 days remaining). No confirmatory artifacts exist (empty artifact list); nothing has been executed.
- **BRAIN-001**: RESOLVED_VERIFIED. No v2 research work authorized — only stewardship monitoring permitted.

## Required Actions

1. Verify git state: `git rev-parse HEAD`, `git ls-remote origin main`, `git status`. If HEAD differs from the recorded HEAD above, account for the drift delta with `git diff --stat <prior-recorded-HEAD>..<current-HEAD>` and confirm whether intervening commits touched only handoff/next-task copies (or non-source diagnostics).
2. Run all offline verifiers: `python3 scripts/verify_v2_confirmatory_path.py`, `python3 scripts/verify_v2_confirmatory_runbook_1.py`, `python3 scripts/verify_research_v6_spec.py`, `python3 scripts/v6_readiness_preflight.py`, `python3 scripts/verify_research_v2_selection_authorization_1.py`.
3. Confirm expected stable failures (all rc=1; known failure counts: 8, 5, 4, blocker_count=6, 6 respectively; no new regressions vs. the latest handoff entry). Document the exact preflight blocker names: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.
4. Update handoff (`research_state/agent_handoff.md`) — prepend new entry; also update `.kilo/handoff.md` identically.
5. Update all next-task copies identically (`NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`, and `NEXT_AGENT_TASK.md` for completeness) with the then-current HEAD/timestamp and a clear initial task message for the following agent. Do NOT commit.

## Completion Criteria

- All five verifiers re-run and their rc values / failure counts match the stable, documented pattern.
- Handoff entry records current HEAD, drift delta, verifier results, window status, BRAIN-001 status, prompt review, and sync state.
- All next-task copies are byte-identical and carry the then-current HEAD/timestamp (the five durable copies plus `NEXT_AGENT_TASK.md`).
- No commit made; working tree clean or limited to the intended handoff/next-task updates.

## Constraints

- No v1 holdout reuse. No evaluation before window completes. No candle reads. No code changes.
