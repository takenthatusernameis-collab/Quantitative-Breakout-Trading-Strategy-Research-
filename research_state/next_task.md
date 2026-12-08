# Next Agent Task: Stewardship Cycle — v2 Confirmatory Window Monitoring

**Trigger:** Scheduled stewardship cycle for v2 confirmatory window monitoring
**Current HEAD:** `e77c797ced789d504f10274c7bed7183aaa2d304`
**Recorded:** 2026-12-08T15:58:43Z

## Context

The v2 confirmatory window is **in progress** (started 2026-10-19T22:00:00Z). The window requires a minimum of 2,160 closed hourly candles (90 days).

| Parameter | Value |
|-----------|-------|
| Window Start | 2026-10-19T22:00:00Z |
| Earliest Possible End | 2027-01-17T22:00:00Z |
| Evaluation Target | 2027-01-20T02:00:00Z |
| Days Elapsed | ~50 days |
| Days Remaining | ~40 days |

**No v2 research work is authorized** until the confirmatory window completes. This session is for **stewardship only** — verify state, record handoff, no code changes.

## Required Actions

1. **Verify git state:**
   - `git status` — working tree clean
   - `git rev-parse HEAD` == `git ls-remote origin main` — remote synced

2. **Run offline verifiers (read-only, no provider calls):**
   - `python3 scripts/verify_research_v6_spec.py` → expect rc=1, 4 documented code-hash exceptions (stable)
   - `python3 scripts/verify_v2_confirmatory_path.py` → expect rc=1, known hash mismatches (stable)
   - `python3 scripts/v6_readiness_preflight.py` → expect rc=1, evaluation_eligible=false
   - `python3 scripts/verify_research_v2_selection_authorization_1.py` → expect rc=1, authorized value of record retained

3. **Confirm BRAIN-001 status:** RESOLVED_VERIFIED (unchanged)

4. **Update `research_state/agent_handoff.md`** with a new "Latest" entry at the top following the established format:
   - Timestamp: `YYYY-MM-DDTHH:MM:SSZ`
   - HEAD commit hash
   - Drift delta status
   - v2 confirmatory window progress
   - Verifier results (rc=1 with documented stable exceptions)
   - BRAIN-001 status
   - "No v2 research work authorized. Handoff/next-task updates recorded for current HEAD; no new commit made."

5. **Update `research_state/next_task.md`** (this file) with the next scheduled stewardship cycle trigger.

## Constraints

- **No commits** unless explicitly authorized for v2 research work
- **No data fetches** — this is a read-only metadata stewardship cycle
- **No remediation** of documented exceptions without explicit authorization
- The v2 confirmatory window is **single-use**; evaluation runs only once after 2027-01-17T22:00:00Z

## Expected Outcome

A new entry at the top of `research_state/agent_handoff.md` documenting the completed stewardship cycle, and an updated `research_state/next_task.md` for the following cycle.

## Next Trigger

Next stewardship cycle scheduled per project cadence (typically daily while window is active).