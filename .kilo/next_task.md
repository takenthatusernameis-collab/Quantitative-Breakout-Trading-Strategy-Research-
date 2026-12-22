# Next Agent Task: Stewardship Cycle

## Initial task message for the next agent

Perform the routine stewardship cycle at HEAD `fb3f5f6f1a316241ebd079c2ab03d5738a714c7c`: verify the git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status`), run all five offline verifiers, confirm the stable documented failure pattern with no new regressions, update the durable handoff (`research_state/agent_handoff.md`, mirrored at `.kilo/handoff.md`) by prepending a new entry for the current HEAD and timestamp, and write this initial task message identically into all six next-task copies (`NEXT_TASK.md`, `research_state/next_task.md`, `research_state/next_agent_task.md`, `.kilo/next_task.md`, `.kilo/next_agent_task.md`, and `NEXT_AGENT_TASK.md`). Do NOT commit.

## Objective

Perform a routine stewardship cycle to verify repository state, run all five offline verifiers, and update the durable handoff.

## Current State (from handoff)

- HEAD `fb3f5f6f1a316241ebd079c2ab03d5738a714c7c` (matching origin/main); stewardship cycle completed 2026-12-22T15:20:28Z.
- v2 confirmatory window in progress; earliest end 2027-01-17T22:00:00Z; evaluation target 2027-01-20T02:00:00Z. No confirmatory artifacts exist.
- BRAIN-001: RESOLVED_VERIFIED. No v2 research work authorized — only stewardship monitoring permitted.

## Required Actions

1. Verify git state.
2. Run all five offline verifiers.
3. Confirm stable failures (rc=1; counts 8/5/4/blocker_count=6/6).
4. Update handoff (prepend entry; mirror at .kilo/handoff.md).
5. Update all six next-task copies identically. Do NOT commit.

## Constraints

- No v1 holdout reuse. No evaluation before window completes. No candle reads. No code changes.
