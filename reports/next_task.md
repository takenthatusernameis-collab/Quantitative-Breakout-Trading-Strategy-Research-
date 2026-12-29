# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Latest — 2026-12-29T06:30:00Z @ a63e32581b2634d2faf5357e959f6aef27b54e5e

- Prior agent task (2026-12-29T06:25:00Z) recorded as complete at HEAD `58becc84827ab04020806ec55474ea8bb9c7e801`; this cycle re-verified it at current HEAD `a63e32581b2634d2faf5357e959f6aef27b54e5e` (matches origin/main). All five offline verifiers re-run from repo root with stable rc=1 documented failures and no new regressions; durable handoff prepended with this entry; this task message written identically to all nine next-task copies. No commit made.
- Drift delta: prior recorded HEAD `58becc84827ab04020806ec55474ea8bb9c7e801` advanced to current HEAD `a63e32581b2634d2faf5357e959f6aef27b54e5e` via automatic harness checkpoint commit whose only changes are the two durable handoffs and nine next-task copies; path-filtered diff excluding handoff/next-task copies is empty. Working tree clean at verification before this cycle's uncommitted handoff/next-task edits. The earlier drift from `461ed1b1709a990f50e608c91cafd18ce6a3756d` to `58becc84827ab04020806ec55474ea8bb9c7e801` is accounted in the prior entry.
- All five offline verifiers rc=1 stable: verify_v2_confirmatory_path.py (8), verify_v2_confirmatory_runbook_1.py (5), verify_research_v6_spec.py (4), v6_readiness_preflight.py (evaluation_eligible=false, blocker_count=6), verify_research_v2_selection_authorization_1.py (6).
- Failure signatures unchanged: recorded-vs-live hashed-set digest mismatch (recorded `3e8e4169522d962c004a9e649ea8c978e08f52f4d6102bb68737f7d4180ba0ff`, recomputed `8cd17522f0f8161c014d1b919ae65071a2dc4c85112dadbe8947bd00e37ae45e`), missing-`numpy` execution-path check, frozen v1/v2 artifact sha256 mismatches; no new or additional failures.
- Preflight blockers: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.
- v2 confirmatory window in progress; earliest end 2027-01-17T22:00:00Z. Evaluation target 2027-01-20T02:00:00Z. No artifacts. BRAIN-001 RESOLVED_VERIFIED. No v2 research authorized.
- Handoff sync: both durable handoff files kept byte-identical; all nine next-task copies refreshed byte-identically this cycle.
- Prompt review: NO_PROMPT_CHANGE_JUSTIFIED. No code changes. No commit made.

## Objective

Perform a routine stewardship cycle at the current HEAD recorded at the time of this message, `a63e32581b2634d2faf5357e959f6aef27b54e5e` (the automatic harness checkpoint may advance HEAD after this message is written): verify v2 confirmatory window status, re-run all five offline verifiers from repo root, confirm stable documented failures with no new regressions, account for git drift from prior recorded HEAD `58becc84827ab04020806ec55474ea8bb9c7e801` to the actual current HEAD (expected `a63e32581b2634d2faf5357e959f6aef27b54e5e`, possibly advanced by a further automatic harness checkpoint commit whose only changes are the two durable handoffs and nine next-task copies), prepend a new Latest entry to both durable handoff files, and write this task message identically to all nine next-task copies. Do not start v2 research/evaluation; do not read confirmatory-window candles.

## Current State

- HEAD: `a63e32581b2634d2faf5357e959f6aef27b54e5e` (matches origin/main at the time this message was written; the automatic harness checkpoint may advance it before the next agent starts — re-verify the actual current HEAD and account for any drift from `a63e32581b2634d2faf5357e959f6aef27b54e5e`).
- v2 confirmatory window in progress; earliest end 2027-01-17T22:00:00Z. Evaluation target 2027-01-20T02:00:00Z. No artifacts. BRAIN-001 RESOLVED_VERIFIED. No v2 research authorized.
- Verifier baseline (all rc=1): verify_v2_confirmatory_path.py (8), verify_v2_confirmatory_runbook_1.py (5), verify_research_v6_spec.py (4), v6_readiness_preflight.py (evaluation_eligible=false, blocker_count=6), verify_research_v2_selection_authorization_1.py (6).

## Required Actions

1. Verify git state (rev-parse HEAD, ls-remote, status) and account for git drift from prior recorded HEAD `58becc84827ab04020806ec55474ea8bb9c7e801` to the actual current HEAD (expected `a63e32581b2634d2faf5357e959f6aef27b54e5e`, possibly advanced by a further automatic harness checkpoint commit whose only changes are the two durable handoffs and nine next-task copies).
2. Run the five offline verifiers from repo root; expect rc=1 stable failures.
3. Prepend a new Latest entry to both durable handoff files and keep them byte-identical.
4. Write this task message identically to all nine next-task copies.
5. No commits.

## Constraints

- No v2 research/evaluation until window ends.
- Do not read confirmatory-window candles.
- Do not modify v1/v2 artifacts or configs.
- No commit unless explicitly requested.

**This is a routine stewardship cycle. The confirmatory window is not yet complete.**
