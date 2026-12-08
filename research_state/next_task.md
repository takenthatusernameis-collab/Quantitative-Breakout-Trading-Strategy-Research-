# Next Agent Task — Stewardship Cycle

**Recorded:** 2026-12-08T15:00:16Z
**Current HEAD:** `2cb0ba4277af7bfe9079b6ee9d98088ba67859b6` (matches remote; working tree clean)

## Current State

- **v2 confirmatory window:** In progress since 2026-10-19T22:00:00Z
  - Earliest end: 2027-01-17T22:00:00Z (~40 days remaining)
  - Evaluation target: 2027-01-20T02:00:00Z
  - **No v2 research work authorized** until window completes

- **Verification status (all stable, documented exceptions):**
  - `verify_research_v6_spec.py`: rc=1 (4 code-hash constraint exceptions)
  - `verify_v2_confirmatory_path.py`: rc=1 (known hash mismatches)
  - `v6_readiness_preflight.py`: rc=1 (`evaluation_eligible=false`)
  - `verify_research_v2_selection_authorization_1.py`: rc=1 (authorized value retained)

- **BRAIN-001:** RESOLVED_VERIFIED

## Next Agent Instructions

This is a **routine stewardship cycle**. No research work is authorized.

**Required actions:**
1. Verify `git rev-parse HEAD` == `git ls-remote origin main`
2. Confirm working tree is clean (`git status`)
3. Run the four verification scripts above to confirm stable exceptions
4. Record a new stewardship cycle entry in `research_state/agent_handoff.md` with:
   - Current timestamp (ISO 8601 UTC)
   - Current HEAD commit
   - Drift delta status
   - Verification script results
   - v2 confirmatory window status
   - Authorization status
5. Update this `next_task.md` for the following agent

**Do NOT:**
- Run any v2 research code
- Read confirmatory window candles
- Execute selection or backtest campaigns
- Modify any frozen artifacts (configs/, research/ manifests)

The next stewardship cycle should run approximately daily until the v2 confirmatory window ends (2027-01-17T22:00:00Z).