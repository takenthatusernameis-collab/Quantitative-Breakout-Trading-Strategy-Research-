# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Latest — stewardship cycle completed (2026-12-29T00:04:58Z)
- Git state: HEAD `fbc2aefaa682a22accd6aff3ee9a89b2d40a6994` == `origin/main`; working tree clean. Documented HEAD `ee3369070bece9d3d45cfa76402ea35d006f68e7` advanced via automatic harness checkpoint (11 files, all handoff/next-task copies only); accounted for — tree clean and consistent, no remediation needed (path-filtered diff excluding handoff/next-task copies is empty — non-source).
- v2 confirmatory window still in progress; earliest end 2027-01-17T22:00:00Z (~19.9 days remaining). No artifacts. No v2 research authorized. No confirmatory-window candles read.
- All five offline verifiers re-run from repo root; all rc=1 with stable documented failures, no new regressions:
  - verify_v2_confirmatory_path.py — rc=1, 8 failures
  - verify_v2_confirmatory_runbook_1.py — rc=1, 5 failures
  - verify_research_v6_spec.py — rc=1, 4 failures
  - v6_readiness_preflight.py — rc=1, evaluation_eligible=false, blocker_count=6
  - verify_research_v2_selection_authorization_1.py — rc=1, 6 failures
- Both durable handoff files (.kilo/handoff.md, research_state/agent_handoff.md) kept byte-identical; this task message written identically to all next-task copies.

## Objective
Perform a routine stewardship cycle: verify v2 confirmatory window status, re-run all five offline verifiers from repo root at current HEAD, confirm stable documented failures with no new regressions, account for git drift, prepend a new Latest entry to both durable handoff files, and write this task message identically to all next-task copies. Do not start v2 research/evaluation; do not read confirmatory-window candles.

## Current State (as of 2026-12-29T00:04:58Z)
- HEAD: fbc2aefaa682a22accd6aff3ee9a89b2d40a6994 (matches origin/main).
- v2 confirmatory window in progress; earliest end 2027-01-17T22:00:00Z (~19.9 days remaining). Evaluation target 2027-01-20T02:00:00Z (~22.0 days remaining). No artifacts. BRAIN-001 RESOLVED_VERIFIED. No v2 research authorized.
- Verifier baseline (all rc=1): verify_v2_confirmatory_path.py (8), verify_v2_confirmatory_runbook_1.py (5), verify_research_v6_spec.py (4), v6_readiness_preflight.py (evaluation_eligible=false, blocker_count=6), verify_research_v2_selection_authorization_1.py (6).
- Preflight blockers: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.

## Required Actions
1. Verify git state (rev-parse HEAD, ls-remote, status).
2. Run the five offline verifiers from repo root; expect rc=1 stable failures.
3. Prepend a new Latest entry to both durable handoff files and keep them byte-identical.
4. Write this task message identically to all next-task copies.
5. No commits.

## Constraints
- No v2 research/evaluation until window ends.
- Do not read confirmatory-window candles.
- Do not modify v1/v2 artifacts or configs.
- No commit unless explicitly requested.

**This is a routine stewardship cycle. The confirmatory window is not yet complete.**
