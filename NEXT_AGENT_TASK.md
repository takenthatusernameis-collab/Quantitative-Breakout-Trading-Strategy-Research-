# Next Agent Task: Stewardship Cycle

## Initial task message for the next agent

Perform the routine stewardship cycle at HEAD `1ffee466edc90dd4e171d12a88dc0c3d0b251885`: verify the git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status`), run all five offline verifiers, confirm the stable documented failure pattern with no new regressions, update the durable handoff (`research_state/agent_handoff.md`, mirrored at `.kilo/handoff.md`) by prepending a new entry for the current HEAD and timestamp, and write this initial task message identically into all six next-task copies (`NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`, and `NEXT_AGENT_TASK.md`). Do NOT commit. At handoff, HEAD is `1ffee466edc90dd4e171d12a88dc0c3d0b251885` (matching origin/main; the working tree was clean at verification before this cycle's uncommitted handoff/next-task edits, which an automatic checkpoint commit may sweep into a new HEAD before the next agent begins, so the next agent should verify HEAD and account for any drift from `037a91d3ed6811d0e07474078d80c170f8f4d353` as non-source). The prior recorded HEAD was `037a91d3ed6811d0e07474078d80c170f8f4d353` (the latest handoff entry before this cycle's update, 2026-12-22T15:13:16Z stewardship cycle entry); the intervening diff between `037a91d3ed6811d0e07474078d80c170f8f4d353` and `1ffee466edc90dd4e171d12a88dc0c3d0b251885` touched 8 files: 66 insertions(+), 30 deletions(-); all touched durable handoff/next-task copies swept in by automatic harness checkpoint commit `1ffee466edc90dd4e171d12a88dc0c3d0b251885`; path-filtered diff excluding those files is empty — non-source workflow diagnostic. That checkpoint commit swept in the 2026-12-22T15:13:16Z handoff entry and next-task refresh, so the working tree was clean when this cycle began. The six next-task copies carried the 2026-12-22T15:13:16Z @ `037a91d3ed6811d0e07474078d80c170f8f4d353` text at the start of this cycle (matching the prior handoff entry); this message refreshes them now.

## Objective

Perform a routine stewardship cycle to verify repository state, run all five offline verifiers, and update the durable handoff.

## Current State (from handoff)

- **HEAD: `1ffee466edc90dd4e171d12a88dc0c3d0b251885`** (matching origin/main; non-source checkpoint sweep from `037a91d3ed6811d0e07474078d80c170f8f4d353`) — stewardship cycle completed at 2026-12-22T15:17:47Z @ `1ffee466edc90dd4e171d12a88dc0c3d0b251885`; drift delta accounted for (prior recorded HEAD `037a91d3ed6811d0e07474078d80c170f8f4d353` corrected to `1ffee466edc90dd4e171d12a88dc0c3d0b251885`; intervening diff 8 files: 66 insertions(+), 30 deletions(-); path-filtered diff empty of source changes — non-source).
- **Latest handoff entry before this cycle's update**: 2026-12-22T15:13:16Z @ `037a91d3ed6811d0e07474078d80c170f8f4d353` (previous stewardship cycle; all five verifiers rc=1 stable with known failure counts 8/5/4/blocker_count=6/6; no v2 research authorized). This cycle's new entry (2026-12-22T15:17:47Z @ `1ffee466edc90dd4e171d12a88dc0c3d0b251885`) is prepended to the handoff and mirrored at `.kilo/handoff.md`; automatic harness checkpoint commits may sweep this cycle's uncommitted edits into a new HEAD; account for that drift as non-source if it occurs.
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z` (~26 days remaining as of 2026-12-22T15:17:47Z); evaluation target `2027-01-20T02:00:00Z` (~28 days remaining). No confirmatory artifacts exist (empty artifact list); nothing has been executed.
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
- All next-task copies are byte-identical and carry the then-current HEAD/timestamp.
- No commit made; working tree clean or limited to the intended handoff/next-task updates.

## Constraints

- No v1 holdout reuse. No evaluation before window completes. No candle reads. No code changes.
