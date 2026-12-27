# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Objective
Perform a routine stewardship cycle: verify the v2 confirmatory window status, re-run all five offline verifiers from the repo root at current HEAD, confirm stable documented failures with no new regressions, account for git drift, prepend a new Latest entry to both durable handoff files, remove any malformed duplicate entry with empty dynamic fields (retain the superseded 2026-12-23T17:52:27Z entry, which is intentionally marked as such), and write this task message identically to all six next-task copies. Do not start v2 research/evaluation; do not read confirmatory-window candles.

## Current State (as of 2026-12-27T19:18:56Z)
- Latest handoff entry: `2026-12-27T19:18:56Z` @ `4600a908a4386828e3a7aabcc949a14a0959e4fd` (this cycle's stewardship entry; all five verifiers rc=1 stable documented failures, no new regressions; git drift `d75c8a2b6b218d42d3a349ebf9ed255f90c7c736` → `4600a908a4386828e3a7aabcc949a14a0959e4fd` accounted as an automatic non-source checkpoint sweep; no malformed duplicate with empty dynamic fields present; working tree clean before this cycle's edits).
- Prior handoff entry: `2026-12-27T19:17:24Z` @ `d75c8a2b6b218d42d3a349ebf9ed255f90c7c736` (complete entry; no malformed duplicate with empty dynamic fields present; the superseded 2026-12-23T17:52:27Z malformed entry is intentionally retained).
- HEAD: `4600a908a4386828e3a7aabcc949a14a0959e4fd` (matches origin/main). Git drift accounted this cycle: `d75c8a2b6b218d42d3a349ebf9ed255f90c7c736` → `4600a908a4386828e3a7aabcc949a14a0959e4fd` is an automatic harness checkpoint sweep touching only the two durable handoff files (11 insertions each, the 2026-12-27T19:17:24Z entry) and all six next-task copies (4 insertions/4 deletions each); source diff empty.
- v2 confirmatory window: in progress (started `2026-10-19T22:00:00Z`; requires 2,160 closed hourly candles / 90 days). Earliest end `2027-01-17T22:00:00Z` (~21.1 days remaining). Evaluation target `2027-01-20T02:00:00Z`. No artifacts; zero holdout reads. BRAIN-001 RESOLVED_VERIFIED. No v2 research authorized.
- Verifier baseline (all rc=1): verify_v2_confirmatory_path.py (8), verify_v2_confirmatory_runbook_1.py (5), verify_research_v6_spec.py (4), v6_readiness_preflight.py (evaluation_eligible=false, blocker_count=6), verify_research_v2_selection_authorization_1.py (6).
- Preflight blockers: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.

## Required Actions
1. Verify git state (rev-parse HEAD, ls-remote, status).
2. Run the five offline verifiers from the repo root; expect rc=1 stable failures.
3. Prepend a new Latest entry to both durable handoff files and keep them byte-identical; remove any malformed duplicate with empty dynamic fields (do not delete the superseded 2026-12-23T17:52:27Z entry, which is intentionally retained).
4. Write this task message identically to all six next-task copies.
5. No commits.

## Constraints
- No v2 research/evaluation until the window ends (`2027-01-17T22:00:00Z`).
- Do not read confirmatory-window candles.
- Do not modify v1/v2 artifacts or configs.
- Verifier failures are documented/stable; do not remediate without authorization.
- No commit unless explicitly requested.

**This is a routine stewardship cycle. The confirmatory window is not yet complete.**
