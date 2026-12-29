# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Objective

Perform a routine stewardship cycle at current HEAD `fb09cb4d58a1fcc37564d12990b655bd7f8975bf`: verify v2 confirmatory window status, re-run all five offline verifiers from repo root, confirm stable documented failures with no new regressions, account for git drift from prior recorded HEAD `02e0516258ade640e14a81b0ef850502264ae443` to current HEAD `fb09cb4d58a1fcc37564d12990b655bd7f8975bf`, prepend a new Latest entry to both durable handoff files, and write this task message identically to all next-task copies. Do not start v2 research/evaluation; do not read confirmatory-window candles.

## Current State (as of 2026-12-29T03:23:33Z)

- HEAD: `fb09cb4d58a1fcc37564d12990b655bd7f8975bf` (matches origin/main and `git ls-remote origin main`).
- v2 confirmatory window in progress; earliest end 2027-01-17T22:00:00Z (~19.8 days remaining). Evaluation target 2027-01-20T02:00:00Z (~21.9 days remaining). No artifacts. BRAIN-001 RESOLVED_VERIFIED. No v2 research authorized.
- Verifier baseline (all rc=1): verify_v2_confirmatory_path.py (8), verify_v2_confirmatory_runbook_1.py (5), verify_research_v6_spec.py (4), v6_readiness_preflight.py (evaluation_eligible=false, blocker_count=6), verify_research_v2_selection_authorization_1.py (6).
- Preflight blockers: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.

## Required Actions

1. Verify git state (rev-parse HEAD, ls-remote, status) and account for git drift.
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
