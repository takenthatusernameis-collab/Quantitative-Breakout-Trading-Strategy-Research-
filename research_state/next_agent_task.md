# Task for Next Agent: v2 Confirmatory Window Stewardship Cycle

## Objective

Perform a routine stewardship cycle at current HEAD (re-verify actual HEAD and account for drift from `69ecf1adc035e285cc90bd9291531f5f3c3b2ff6`): verify the v2 confirmatory window status, re-run all five offline verifiers from the repo root, confirm stable documented failures with no new regressions, account for git drift, prepend a new Latest entry to both durable handoff files, remove any malformed duplicate entry with empty dynamic fields (retain the superseded 2026-12-23T17:52:27Z entry, which is intentionally marked as such), sync this task message identically to all nine next-task copies, and do not start v2 research/evaluation or read confirmatory-window candles.

## Current State (as of 2026-12-29T08:36:00Z)

- Latest handoff entry: `2026-12-29T08:36:00Z` @ `69ecf1adc035e285cc90bd9291531f5f3c3b2ff6` (this cycle's stewardship entry; all five verifiers rc=1 stable documented failures, no new regressions; drift `f21a99f99a7daaec10d043e50b1ab8b7f49a5dd8` -> `69ecf1adc035e285cc90bd9291531f5f3c3b2ff6` accounted [automatic harness checkpoint sweep; source diff empty]; all nine next-task copies refreshed byte-identically this cycle, including the three reports/ copies that were one cycle behind; this cycle's handoff/next-task edits are intentionally left uncommitted).
- Prior handoff entry: `2026-12-29T08:29:23Z` @ `f21a99f99a7daaec10d043e50b1ab8b7f49a5dd8`.
- HEAD: `69ecf1adc035e285cc90bd9291531f5f3c3b2ff6` (matches origin/main and `git ls-remote origin main`).
- v2 confirmatory window: in progress (opened `2026-10-19T22:00:00Z`; requires 2,160 closed hourly candles / 90 days). Earliest end `2027-01-17T22:00:00Z` (~19.6 days remaining as of 2026-12-29T08:36:00Z). Evaluation target `2027-01-20T02:00:00Z` (~21.7 days remaining). No artifacts; holdout_reads_performed=0; run_started=false. BRAIN-001 RESOLVED_VERIFIED. No v2 research authorized.
- Verifier baseline (all rc=1): verify_v2_confirmatory_path.py (8), verify_v2_confirmatory_runbook_1.py (5), verify_research_v6_spec.py (4), v6_readiness_preflight.py (evaluation_eligible=false, blocker_count=6), verify_research_v2_selection_authorization_1.py (6).
- Preflight blockers: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT, confirmatory_runner BLOCKED_ENGINEERING, selected_configurations_manifest BLOCKED_EXTERNAL, confirmatory_authorization NOT_AUTHORIZED, confirmatory_benchmark BLOCKED_EXTERNAL.
- Handoff sync: both durable handoff files (.kilo/handoff.md, research_state/agent_handoff.md) byte-identical; all nine next-task copies byte-identical this cycle.
- Malformed duplicate check: no malformed duplicate entry with empty dynamic fields; the intentionally retained superseded `2026-12-23T17:52:27Z` entry remains as documented; historical duplicate header groups (399; 398 byte-identical, one trailing-newline difference) are retained append history and left intact; nothing to remove.
- Working tree: contains only the intended handoff/next-task edits, intentionally left uncommitted.

## Required Actions

1. Verify git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status`) and account for drift from `69ecf1adc035e285cc90bd9291531f5f3c3b2ff6`; checkpoint commits may move HEAD between cycles, so re-verify the actual HEAD before relying on this message.
2. Run the five offline verifiers from the repo root; expect rc=1 stable failures and the documented signatures above.
3. Prepend a new Latest entry to both durable handoff files and keep them byte-identical; remove any malformed duplicate with empty dynamic fields (do not delete the retained superseded `2026-12-23T17:52:27Z` entry, which is intentionally retained).
4. Write this task message identically to all nine next-task copies.
5. No commits.

## Constraints

- No v2 research/evaluation until the window ends (`2027-01-17T22:00:00Z`).
- Do not read confirmatory-window candles.
- Do not modify v1/v2 artifacts or configs.
- Verifier failures are documented/stable; do not remediate without authorization.
- No commit unless explicitly requested.

**This is a routine stewardship cycle. The confirmatory window is not yet complete.**