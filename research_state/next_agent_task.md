# Next Agent Task — v2 Confirmatory Window Stewardship

**Context:** The v2 confirmatory window is in progress (started 2026-10-19T22:00:00Z, earliest end 2027-01-17T22:00:00Z). All prerequisites (P1-P5) are complete and hash-bound. The 14 candidate configurations are frozen and authorized for evaluation. No v2 research work is authorized until the confirmatory window completes.

**Current HEAD:** 674f4ab18881e8053c5b4cf981e621b7c61debb3 (clean, synced with origin/main)

**Your Task:** Continue the stewardship cycle pattern:
1. Verify drift delta: `git rev-parse HEAD` == `git ls-remote origin main`; working tree clean
2. Run the standard verification suite (read-only, no provider calls):
   - `python3 scripts/verify_research_v6_spec.py`
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/v6_readiness_preflight.py`
   - `python3 scripts/verify_research_v2_selection_authorization_1.py`
   - `python3 scripts/verify_v2_confirmatory_runbook_1.py`
3. Confirm all return rc=1 with documented stable exceptions only (no new failures)
4. Confirm BRAIN-001 remains RESOLVED_VERIFIED
5. Record a new entry in `research_state/agent_handoff.md` with current timestamp, HEAD, and verification status
6. **Do not make any new commits** beyond the automatic checkpoint if one occurs

**Key Constraints:**
- The v2 confirmatory window requires 2,160 hours (90 days) of fresh, unexposed hourly candles
- Earliest evaluation date: 2027-01-17T22:00:00Z (window end) → 2027-01-20T02:00:00Z (evaluation target)
- No v2 research work (data fetching, evaluation, report generation) is authorized until the window completes
- All verification scripts must remain read-only; no external API calls

**Expected Output:** Updated `research_state/agent_handoff.md` with new stewardship cycle entry. No code changes.

**Authorization:** This task operates under the standing stewardship authorization. No additional v2 research authorization is granted.

**Pending research work (post-window / if authorized):** BRAIN-002 — implement the independent pilot gate validator (design `DESIGN_READY_FOR_DETERMINISTIC_IMPLEMENTATION` in `research_state/brainstorming_queue.md`). BRAIN-001 (real historical market data path) and BRAIN-003 (holdout confirmation) are complete and verified.
