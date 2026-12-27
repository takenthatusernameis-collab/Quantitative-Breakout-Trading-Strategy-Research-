# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Objective
Perform a routine stewardship cycle: verify v2 confirmatory window status, re-run all five offline verifiers from repo root at current HEAD, confirm stable documented failures with no new regressions, account for git drift, prepend a new Latest entry to both durable handoff files, and write this task message identically. Do not start v2 research/evaluation; do not read confirmatory-window candles.

## Current State (as of 2026-12-27T17:29:04Z)
- Latest handoff entry: `2026-12-27T17:27:16Z` @ `5e2dd09db8a819c1cce5fea03f671fce0eec0cf3` (stewardship cycle complete; all five verifiers rc=1 stable documented failures, no new regressions; git drift accounted: HEAD `c0b2382ba4a85b83f2c1f7f8d32a8c37c38c8b8f` → `5e2dd09db8a819c1cce5fea03f671fce0eec0cf3`, matches origin/main; tree clean).
- Prior handoff entry: `2026-12-27T17:25:16Z` @ `c0b2382ba4a85b83f2c1f7f8d32a8c37c38c8b8f`.
- HEAD: `c3e9d3553dd8cf4e133127be2aed1e6536e45306` (matches origin/main).
- v2 confirmatory window: in progress (started 2026-10-19T22:00:00Z; earliest end 2027-01-17T22:00:00Z). Evaluation target 2027-01-20T02:00:00Z. No artifacts; zero holdout reads. BRAIN-001 RESOLVED_VERIFIED. No v2 research authorized.
- Verifier baseline (all rc=1): verify_v2_confirmatory_path.py (8), verify_v2_confirmatory_runbook_1.py (5), verify_research_v6_spec.py (4), v6_readiness_preflight.py (evaluation_eligible=false, blocker_count=6), verify_research_v2_selection_authorization_1.py (6).
- Preflight blockers: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.

## Required Actions
1. Verify git state (rev-parse HEAD, ls-remote, status).
2. Run the five offline verifiers from repo root; expect rc=1 stable failures.
3. Prepend new Latest entry to both durable handoff files, keep byte-identical.
4. Write this task message identically to all next-task copies.
5. No commits.

## Constraints
- No v2 research/evaluation until window ends (2027-01-17T22:00:00Z).
- Do not read confirmatory-window candles.
- Do not modify v1/v2 artifacts or configs.
- Verifier failures documented/stable; do not remediate without authorization.
- No commit unless explicitly requested.

**This is a routine stewardship cycle. The confirmatory window is not yet complete.**
