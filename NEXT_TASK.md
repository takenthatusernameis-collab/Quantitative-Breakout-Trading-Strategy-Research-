# Next Agent Task: Stewardship Cycle

## Objective
Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)
- **HEAD: `7bffa0911b4e15ccbd9fc3238debaf2567587d1f` (matches origin/main; working tree clean) — stewardship cycle completed at 2026-12-09T18:27:34Z; drift delta accounted for (prior recorded HEAD `fd22a093c4ba264ba9b5629b74cc8e6891b4bdbf` corrected); handoff prepended in research_state/agent_handoff.md**
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z` (~39 days remaining); evaluation target `2027-01-20T02:00:00Z` (~41 days remaining)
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

- HEAD `7bffa0911b4e15ccbd9fc3238debaf2567587d1f` matches origin/main; working tree clean.
- All five offline verifiers return rc=1 with stable, documented failures (no new regressions).
- v2 confirmatory window is in progress; earliest end `2027-01-17T22:00:00Z` (~39 days remaining); evaluation target `2027-01-20T02:00:00Z` (~41 days remaining).
- BRAIN-001: RESOLVED_VERIFIED. No v2 research work authorized.

Your task is to run the next stewardship cycle: verify git state (`git rev-parse HEAD`, `git ls-remote origin main`, `git status`), run the five offline verifiers listed above (`scripts/verify_v2_confirmatory_path.py`, `scripts/verify_v2_confirmatory_runbook_1.py`, `scripts/verify_research_v6_spec.py`, `scripts/v6_readiness_preflight.py`, `scripts/verify_research_v2_selection_authorization_1.py`), confirm the expected stable failures (all rc=1), prepend a new handoff entry to `research_state/agent_handoff.md`, and write the initial task message for the following agent. Do not commit — stewardship updates are handoff-only. No evaluation may occur before the confirmatory window completes.
