# Next Agent Task: Stewardship Cycle Continuation

## Objective
Run the periodic stewardship cycle verification to confirm system integrity, update the durable handoff, and maintain authorization state.

## Current State (as of 2026-12-07T15:53:41Z)
- **HEAD**: `3e6671b2ed5021c5600e766d85a750f834a21dbc` (clean working tree, remote in sync). Prior recorded HEAD `4630c76de1cf2cdca5792e7250a9d8d53f864174` was stale; corrected to `3e6671b2ed5021c5600e766d85a750f834a21dbc`.
- **v2 Confirmatory Window**: In progress (~41 days remaining), earliest end `2027-01-17T22:00:00Z`
- **v2 Evaluation**: NOT STARTED (window not complete)
- **Authorization**: Intact (`research_state/campaign_authorization.json` authorized:true)
- **BRAIN-001**: RESOLVED_VERIFIED (data manifest provenance_ok:true, data_min_history_ok:true)

## Required Actions

### 1. Run Verification Suite
```bash
# Core verifiers (read-only, no provider calls)
python3 scripts/verify_research_v6_spec.py
python3 scripts/verify_v2_confirmatory_path.py
python3 scripts/verify_v2_confirmatory_runbook_1.py
python3 scripts/v6_readiness_preflight.py

# Check BRAIN-001 data integrity
python3 -c "import json; d=json.load(open('research/data_manifest.json')); print('provenance_ok:', d.get('provenance_ok'), 'data_min_history_ok:', d.get('data_min_history_ok'))"
```

### 2. Check Git State
```bash
git status
git rev-parse HEAD
git ls-remote origin main
```

### 3. Update Handoff
- Prepend a new "## Latest — <timestamp> @ `<HEAD>` (stewardship cycle complete)" entry to `research_state/agent_handoff.md`
- Include: drift delta (account for any change from the previously recorded HEAD), window status, verifier results, authorization state, known exceptions
- Do NOT commit (per standing instruction: handoff/next-task updates recorded; no commit made)

### 4. Known Stable Exceptions (DO NOT REMEDIATE)
The following 4 code-hash constraint exceptions are documented and stable:
1. `the identity source v2 names a manifest hash the manifest does not carry`
2. `the identity source v2 names a file sha256 that does not match the file`
3. `the recorded hashed-set canonical digest is 3e8e4169522d962c004a9e649ea8c978e08f52f4d6102bb68737f7d4180ba0ff, recomputed 8cd17522f0f8161c014d1b919ae65071a2dc4c85112dadbe8947bd00e37ae45e`
4. `the recorded authorized ordered code hash is not the value of record in campaign_authorization.json`

These require explicit authorization to remediate. Do not attempt to fix them.

## Next Evaluation Gate
- **v2 confirmatory evaluation**: Not before `2027-01-17T22:00:00Z` (window end)
- **v6 readiness evaluation**: Not before `2027-01-20T02:00:00Z` (EVALUATION_NOT_BEFORE)

## Acceptance Suite
- `tests/test_v6_confirmatory.py` (38 tests)
- `tests/test_v6_readiness_preflight.py` (10 tests)
- **Note**: pytest unavailable in this environment; suite not run. Record this limitation.

## Deliverable
Updated `research_state/agent_handoff.md` with new stewardship cycle entry at current HEAD.
