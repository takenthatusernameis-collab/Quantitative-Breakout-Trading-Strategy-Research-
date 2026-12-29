# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Latest — Stewardship Cycle 2026-12-29T05:13:29Z

- HEAD drift accounted for: actual HEAD `45312fe3b0464829e21b16797b3b6897ca748ca2` supersedes documented `3ccf7b7da7a61b7fc5e1652aee7e9ba7ffd00540`; both match `origin/main`; working tree clean; no uncommitted drift.
- Five offline verifiers re-run from repo root; all rc=1 stable failures, no new regressions: verify_v2_confirmatory_path.py (rc=1), verify_v2_confirmatory_runbook_1.py (rc=1), verify_research_v6_spec.py (rc=1), v6_readiness_preflight.py (rc=1, blocker_count=6, evaluation_eligible=false), verify_research_v2_selection_authorization_1.py (rc=1).
- v2 confirmatory window still in progress; earliest end 2027-01-17T22:00:00Z; evaluation target 2027-01-20T02:00:00Z. No artifacts. BRAIN-001 RESOLVED_VERIFIED. No v2 research performed; no confirmatory-window candles read. No commits.

## Objective

Perform a routine stewardship cycle at current HEAD `3ccf7b7da7a61b7fc5e1652aee7e9ba7ffd00540`: verify v2 confirmatory window status, re-run all five offline verifiers from repo root, confirm stable documented failures with no new regressions, account for git drift, prepend a new Latest entry to both durable handoff files, and write this task message to all next-task copies. Do not start v2 research/evaluation; do not read confirmatory-window candles.

## Current State (as of 2026-12-29T04:45:00Z)

- HEAD: `3ccf7b7da7a61b7fc5e1652aee7e9ba7ffd00540` (matches origin/main).
- v2 confirmatory window in progress; earliest end 2027-01-17T22:00:00Z. Evaluation target 2027-01-20T02:00:00Z. No artifacts. BRAIN-001 RESOLVED_VERIFIED. No v2 research authorized.
- Verifier baseline (all rc=1): verify_v2_confirmatory_path.py (8), verify_v2_confirmatory_runbook_1.py (5), verify_research_v6_spec.py (4), v6_readiness_preflight.py (evaluation_eligible=false, blocker_count=6), verify_research_v2_selection_authorization_1.py (6).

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
