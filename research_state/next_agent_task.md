# Next Agent Task — Stewardship Cycle

**Recorded:** 2026-12-07T15:41:32Z
**Trigger:** Completion of stewardship cycle at commit `3f66274e`
**Handoff Reference:** `research_state/agent_handoff.md` (latest entry)

## Objective

Perform the next scheduled stewardship cycle to verify project integrity during the v2 confirmatory window.

## Current State (from handoff)

- **Current HEAD:** `3f66274ed57094e9cc288040b956e917ff7dad42`
- **Remote:** Synchronized (`git rev-parse HEAD` == `git ls-remote origin main`)
- **Working tree:** Clean
- **v2 confirmatory window:** IN PROGRESS (started 2026-10-19T22:00:00Z)
- **Earliest window end:** 2027-01-17T22:00:00Z (~41 days remaining)
- **v2 evaluation:** NOT STARTED (window not complete)
- **Authorization:** No v2 research work authorized until window ends (`campaign_authorization.json` authorized:true)
- **Verifier:** rc=1 with 4 documented code-hash constraint exceptions (stable)
- **Acceptance suite:** not run (pytest unavailable in this environment)
- **Readiness preflight:** rc=1, evaluation_eligible:false, evaluation target `2027-01-20T02:00:00Z`
- **BRAIN-001:** RESOLVED_VERIFIED (`research/data_manifest.json` provenance_ok:true, data_min_history_ok:true)
- **Holdout evaluation:** Date-gated until 2027-01-20T02:00:00Z; NOT started (`research/holdout_campaign_result.json` absent)

## Required Actions

1. **Verify drift delta:**
   - `git rev-parse HEAD` == `git ls-remote origin main`
   - Working tree clean (no uncommitted changes except handoff/next-task updates)

2. **Run verification suite:**
   - `python3 scripts/verify_research_v6_spec.py` (expect rc=1 with 4 known exceptions)
   - `python3 scripts/v6_readiness_preflight.py` (confirm evaluation still date-gated, target `2027-01-20T02:00:00Z`)
   - Acceptance suite: `python3 -m pytest tests/test_v6_confirmatory.py tests/test_v6_readiness_preflight.py -v` (expect 48/48; note pytest unavailable in this environment)

3. **Check authorization state:**
   - `research_state/campaign_authorization.json` → `authorized: true`
   - Confirm no unauthorized v2 research work has been attempted

4. **Confirm holdout gating:**
   - `scripts/v6_readiness_preflight.py` reports evaluation target `2027-01-20T02:00:00Z`
   - `research/holdout_campaign_result.json` absent (not started)

5. **Update handoff:**
   - Prepend new "Latest —" entry to `research_state/agent_handoff.md` and `.kilo/handoff.md` (byte-identical pairs) with current timestamp, HEAD commit, and verification results
   - Do NOT commit (per do-not-commit instruction for stewardship handoff updates)

6. **Write next task message:**
   - Update `research_state/next_agent_task.md`, `.kilo/next_task.md`, and `research_state/next_task.md` for the subsequent agent

## Expected Outcome

- Handoff updated with new stewardship cycle entry
- No code changes made
- No commits made (unless explicitly authorized for a checkpoint)
- Next agent task message written for subsequent cycle

## Constraints

- **DO NOT** run v2 confirmatory evaluation (window not complete)
- **DO NOT** modify v2 frozen artifacts (universe manifest, data manifest, candidate manifest, protocol, authorization, runbook)
- **DO NOT** remediate the 4 documented code-hash constraint exceptions without explicit authorization
- **DO NOT** commit handoff/next-task updates (byte-identical pairs per do-not-commit instruction)

## Next Scheduled Cycle

Approximately 24 hours from this cycle, or as needed per project cadence.

---
*This task message is for the next agent in the stewardship rotation. The v2 confirmatory window remains the governing constraint — no evaluation work is authorized until after 2027-01-17T22:00:00Z.*
