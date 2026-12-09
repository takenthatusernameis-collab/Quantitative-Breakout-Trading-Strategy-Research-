# Next Agent Task: Stewardship Cycle

## Objective
Perform a routine stewardship cycle to verify repository state, run offline verifiers, and update the durable handoff.

## Current State (from handoff)
- **HEAD: `a10fc4ac9d7ab1c511280ef62feaaac276b646c0` (matches origin/main; working tree clean) — stewardship cycle completed at 2026-12-09T16:11:49Z; drift delta accounted for (prior recorded HEAD `709d875e89eaec6bc742eafa6fd28d38afee7014` corrected); handoff prepended in research_state/agent_handoff.md**
- **v2 confirmatory window**: In progress; earliest end `2027-01-17T22:00:00Z`; evaluation target `2027-01-20T02:00:00Z` (~38 days remaining)
- **No v2 research work authorized** — only stewardship monitoring permitted

## Required Actions

1. **Verify git state**
   ```bash
   git rev-parse HEAD
   git ls-remote origin main
   git status
   ```
   Confirm HEAD matches remote and working tree is clean.

2. **Run all offline verifiers** (read-only, no provider calls, no candle reads):
   ```bash
   python3 scripts/verify_v2_confirmatory_path.py
   python3 scripts/verify_v2_confirmatory_runbook_1.py
   python3 scripts/verify_research_v6_spec.py
   python3 scripts/v6_readiness_preflight.py
   python3 scripts/verify_research_v2_selection_authorization_1.py
   ```

3. **Confirm expected results** (all stable, documented failures):
   - `verify_v2_confirmatory_path.py`: rc=1, known hash mismatches (source tree digest drift, `candidate_manifest_v2.json`, `universe_manifest_v2.json`, `research_v2_execution.json`, v1 campaign code hash)
   - `verify_v2_confirmatory_runbook_1.py`: rc=1, same known hash mismatches
   - `verify_research_v6_spec.py`: rc=1, 4 documented code-hash exceptions
   - `v6_readiness_preflight.py`: rc=1, `evaluation_eligible=false`
   - `verify_research_v2_selection_authorization_1.py`: rc=1, authorized value of record retained

4. **Update handoff** (`research_state/agent_handoff.md`)
   - Prepend new "Latest — <timestamp> @ <HEAD> (stewardship cycle complete)" entry
   - Record drift delta (if any), verification results, window progress, BRAIN-001 status
   - Note: "No v2 research work authorized. Stewardship cycle complete; handoff/next-task updated for current HEAD; no new commit made."

5. **Do NOT commit** — stewardship updates are handoff-only; no repository changes.

## Constraints
- **No v1 holdout reuse** — confirmatory window is fresh, separate from v1
- **No evaluation before window completes** — earliest `2027-01-17T22:00:00Z`
- **No candle reads** — verifiers are offline only
- **No code changes** — this is a monitoring cycle only

## Next Evaluation Window
When the confirmatory window completes (after `2027-01-17T22:00:00Z`), a separate authorized session will:
1. Fetch 2,160 closed hourly candles (2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z) for 14 in-scope assets
2. Run `v2_confirmatory.runner.run_confirmatory` with the frozen execution path
3. Verify outputs with the offline verifiers
4. Produce the v2 holdout report per `holdout.v2_holdout_report_required_fields`

## Handoff Files to Reference
- `reports/handoff_v2_confirmatory_ready.md` — full confirmatory window definition
- `reports/handoff_v2_confirmatory_window_status.md` — current window status
- `reports/handoff_v2_candidate_freeze_complete.md` — frozen candidate manifest
- `configs/research_v2_confirmatory_authorization_1.json` — single-run authorization

## Initial Task Message for the Next Agent

The prior stewardship cycle is complete. The repository is in a clean, monitored state:

- HEAD `a10fc4ac9d7ab1c511280ef62feaaac276b646c0` matches origin/main; working tree clean.
- All five offline verifiers return rc=1 with stable, documented failures (no new regressions).
- v2 confirmatory window is in progress; earliest end `2027-01-17T22:00:00Z`; evaluation target `2027-01-20T02:00:00Z` (~38 days remaining).
- BRAIN-001: RESOLVED_VERIFIED. No v2 research work authorized.

Your task is to run the next stewardship cycle: verify git state, run the five offline verifiers listed above, confirm the expected stable failures, prepend a new handoff entry to `research_state/agent_handoff.md`, and write the initial task message for the following agent. Do not commit — stewardship updates are handoff-only. No evaluation may occur before the confirmatory window completes.
