# Next Agent Task: Stewardship Cycle

## Objective
Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)
- **HEAD: `ae1ddb1c6c56ea38d89bef49a65af7d87a98247f` (matches origin/main; working tree clean) — stewardship cycle completed at 2026-12-09T17:39:50Z; drift delta accounted for (prior recorded HEAD `25fdf87096abcee5c3598c5eb53058f446469fd0` corrected); handoff prepended in research_state/agent_handoff.md**
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z`; evaluation target `2027-01-20T02:00:00Z` (~38 days remaining)
- **No v2 research work authorized** — only stewardship monitoring permitted

## Required Actions
1. Verify git state: `git rev-parse HEAD`, `git ls-remote origin main`, `git status`.
2. Run all offline verifiers:
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/verify_v2_confirmatory_runbook_1.py`
   - `python3 scripts/verify_research_v6_spec.py`
   - `python3 scripts/v6_readiness_preflight.py`
   - `python3 scripts/verify_research_v2_selection_authorization_1.py`
3. Confirm expected stable failures (all rc=1).
4. Update handoff (`research_state/agent_handoff.md`) — prepend new entry.
5. Do NOT commit.

## Constraints
- No v1 holdout reuse.
- No evaluation before window completes.
- No candle reads.
- No code changes.

## Initial Task Message for the Next Agent

The prior stewardship cycle is complete. The repository is in a clean, monitored state:

- HEAD `ae1ddb1c6c56ea38d89bef49a65af7d87a98247f` matches origin/main; working tree clean.
- All five offline verifiers return rc=1 with stable, documented failures (no new regressions).
- v2 confirmatory window is in progress; earliest end `2027-01-17T22:00:00Z`; evaluation target `2027-01-20T02:00:00Z` (~38 days remaining).
- BRAIN-001: RESOLVED_VERIFIED. No v2 research work authorized.

Your task is to run the next stewardship cycle: verify git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status`), run the five offline verifiers listed above (`scripts/verify_v2_confirmatory_path.py`, `scripts/verify_v2_confirmatory_runbook_1.py`, `scripts/verify_research_v6_spec.py`, `scripts/v6_readiness_preflight.py`, `scripts/verify_research_v2_selection_authorization_1.py`), confirm the expected stable failures (all rc=1), prepend a new handoff entry to `research_state/agent_handoff.md`, and write the initial task message for the following agent. Do not commit — stewardship updates are handoff-only. No evaluation may occur before the confirmatory window completes.
