# Next Agent Task: Stewardship Cycle

## Objective
Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)
- **HEAD: `7a905a411de6637d525589d03fbbbb35ba52e3ca` (matches origin/main; working tree clean at verification) — stewardship cycle completed at 2026-12-13T09:13:33Z; drift delta accounted for (prior recorded HEAD `52c8537c47978da50e8991dd76811d16f4ed9c76` corrected)**
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z` (~35 days remaining); evaluation target `2027-01-20T02:00:00Z` (~38 days remaining)
- **No v2 research work authorized** — only stewardship monitoring permitted

## Required Actions
1. Verify git state: `git rev-parse HEAD`, `git ls-remote origin main`, `git status`.
2. Run all offline verifiers (verify_v2_confirmatory_path.py, verify_v2_confirmatory_runbook_1.py, verify_research_v6_spec.py, v6_readiness_preflight.py, verify_research_v2_selection_authorization_1.py).
3. Confirm expected stable failures (all rc=1).
4. Update handoff (`research_state/agent_handoff.md`) — prepend new entry; also update `.kilo/handoff.md`.
5. Update all next-task copies. Do NOT commit.

## Constraints
- No v1 holdout reuse. No evaluation before window completes. No candle reads. No code changes.
