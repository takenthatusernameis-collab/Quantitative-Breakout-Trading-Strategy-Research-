## Next Task — 2026-12-17T22:15:19Z @ ff0feaef055edd29a2ecb42568817a80241b8acc

**Objective:** Run the next stewardship cycle. Verify the v2 confirmatory window status and all offline verifiers. Update the durable handoff.

**Steps:**
1. Confirm `git rev-parse HEAD` == `git ls-remote origin main` (current HEAD: `ff0feaef055edd29a2ecb42568817a80241b8acc`).
2. Run all five offline verifiers:
   - `python3 scripts/verify_v2_confirmatory_path.py`
   - `python3 scripts/verify_v2_confirmatory_runbook_1.py`
   - `python3 scripts/verify_research_v6_spec.py`
   - `python3 scripts/v6_readiness_preflight.py`
   - `python3 scripts/verify_research_v2_selection_authorization_1.py`
3. Verify each returns rc=1 with the same stable, documented failures (no new regressions).
4. Confirm v2 confirmatory window still `NOT_STARTED`, earliest end `2027-01-17T22:00:00Z`, evaluation target `2027-01-20T02:00:00Z`.
5. Confirm BRAIN-001 remains `RESOLVED_VERIFIED` (no v2 research work authorized).
6. Prompt review: `NO_PROMPT_CHANGE_JUSTIFIED` unless a prompt-level defect is demonstrated.
7. Prepend a new "Latest" entry to both `research_state/agent_handoff.md` and `.kilo/handoff.md` with the current timestamp, HEAD, and verification results.
8. Leave the handoff/next-task updates uncommitted; do not modify any source files.

**Expected outcome:** Updated handoff files reflecting this cycle's verification. Working tree clean except for the uncommitted handoff/next-task edits.