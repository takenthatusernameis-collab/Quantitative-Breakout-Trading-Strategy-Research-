# Next Agent Task: Stewardship Cycle

**Recorded:** 2026-12-09T13:34:33Z
**Current HEAD:** 6dabaa9f4e1e416c84a892d26ee633413a886b24
**Status:** v2 confirmatory window in progress (~57% complete, ~39 days remaining)

## Objective
Perform a stewardship cycle to:
1. Verify git HEAD matches remote (drift check)
2. Run all offline verifiers (read-only, no provider calls)
3. Update the durable handoff (`research_state/agent_handoff.md`) with current state
4. Write a new `next_task.md` for the subsequent agent

## Current State Summary

### v2 Confirmatory Window
- **Window start:** 2026-10-19T22:00:00Z
- **Earliest end:** 2027-01-17T22:00:00Z (2,160 hours / 90 days required)
- **Evaluation target:** 2027-01-20T02:00:00Z
- **Progress:** ~51 days elapsed (~57% of window)
- **Status:** Window in progress — evaluation blocked until after 2027-01-17T22:00:00Z

### Candidate Set (Frozen)
14 configurations selected, all `CANDIDATE_PENDING_HOLDOUT`:
- ADAUSDT:cfg_0073, AVAXUSDT:cfg_0246, BNBUSDT:cfg_0089, DOGEUSDT:cfg_0736
- ETHUSDT:cfg_1241, HBARUSDT:cfg_0772, LTCUSDT:cfg_0084, NEARUSDT:cfg_1564
- SOLUSDT:cfg_0732, SUIUSDT:cfg_0507, UNIUSDT:cfg_1570, XLMUSDT:cfg_0124
- XRPUSDT:cfg_0041, ZECUSDT:cfg_0270

### Assets Without Candidates (Reported)
- BCHUSDT — INSUFFICIENT_EVIDENCE
- BTCUSDT — NO_CANDIDATE
- LINKUSDT — INSUFFICIENT_EVIDENCE
- TRXUSDT — INSUFFICIENT_EVIDENCE

### Verification Results (All Stable Documented Failures)
Run these verifiers (all expected rc=1 with known failures):

```bash
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
python3 scripts/verify_research_v6_spec.py
python3 scripts/v6_readiness_preflight.py
python3 scripts/verify_research_v2_selection_authorization_1.py
```

**Known failures (expected, do not fix):**
- Source tree canonical digest drift (checkout enumeration order)
- `research/candidate_manifest_v2.json` hash mismatch (pre-existing v1 artifact)
- `research/universe_manifest_v2.json` hash mismatch
- `configs/research_v2_execution.json` hash mismatch (updated during candidate freeze)
- V1 campaign authorization code hash changed (pre-existing)
- v6_readiness_preflight: 6 blockers (confirmatory scope, retrieval contract, runner, manifest, authorization, benchmark)
- verify_research_v6_spec.py: 4 documented code-hash exceptions

### Authorization Status
- **No v2 research work authorized** — the confirmatory evaluation requires separate explicit authorization per `configs/research_v2_confirmatory_authorization_1.json` (permits at most one logical run)
- **BRAIN-001:** RESOLVED_VERIFIED

## Required Actions

1. **Check drift:** `git status && git rev-parse HEAD && git ls-remote origin main`
2. **Run all 5 verifiers** listed above
3. **Update `research_state/agent_handoff.md`** — prepend new entry with timestamp, HEAD, verifier results, window status
4. **Write new `research_state/next_task.md`** — for the subsequent agent (this file)
5. **Do not commit** — working tree should remain clean; no new commit made

## Constraints
- All verifiers are read-only (no network calls, no mutations)
- No v2 research work is authorized
- The confirmatory window cannot be evaluated until after 2027-01-17T22:00:00Z
- Working tree must remain clean

## Next Evaluation Window
After 2027-01-17T22:00:00Z, a separate authorized session may:
1. Fetch confirmatory window data (2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z, 1h closed candles)
2. Run `v2_confirmatory.runner.run_confirmatory`
3. Verify with offline verifiers
4. Produce v2 holdout report per `holdout.v2_holdout_report_required_fields`

---
**Handoff complete.** Stewardship cycle documented; next agent should repeat this cycle.