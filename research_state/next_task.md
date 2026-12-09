# Next Agent Task: Stewardship Cycle

## Objective
Run the periodic stewardship cycle to verify the current state of the v2 confirmatory window and update the durable handoff.

## Context
- **Current HEAD**: `fec93c9a5d11afb663bb0ef7b12e0f4d2cb2ba6b` (matches origin/main)
- **Working tree**: Clean
- **v2 confirmatory window**: In progress since 2026-10-19T22:00:00Z
- **Earliest window end**: 2027-01-17T22:00:00Z (~39 days remaining)
- **Evaluation target**: 2027-01-20T02:00:00Z
- **BRAIN-001**: RESOLVED_VERIFIED
- **No v2 research work authorized** — only stewardship/monitoring cycles permitted

## Required Actions

1. **Verify current git state**
   ```bash
   git rev-parse HEAD
   git ls-remote origin main
   git status
   ```

2. **Run offline verifiers** (all read-only, expected rc=1 with stable documented failures):
   ```bash
   python3 scripts/verify_v2_confirmatory_path.py
   python3 scripts/verify_v2_confirmatory_runbook_1.py
   python3 scripts/verify_research_v6_spec.py
   python3 scripts/v6_readiness_preflight.py
   python3 scripts/verify_research_v2_selection_authorization_1.py
   ```

3. **Update the durable handoff** (`research_state/agent_handoff.md`)
   - Add new entry at top with current timestamp and HEAD
   - Document drift delta (if any)
   - Record verifier results
   - Confirm v2 confirmatory window status
   - Note BRAIN-001 status
   - State "No v2 research work authorized"

4. **Do NOT make any commits** — stewardship cycles update handoff only

## Expected Verifier Results (Stable)
- `verify_v2_confirmatory_path.py`: ok=false, known hash mismatches (source tree canonical digest drift, candidate_manifest_v2.json, universe_manifest_v2.json, v1 campaign code hash)
- `verify_v2_confirmatory_runbook_1.py`: ok=false, known hash mismatches
- `verify_research_v6_spec.py`: ok=false, 4 documented code-hash exceptions
- `v6_readiness_preflight.py`: evaluation_eligible=false (blocker_count=6)
- `verify_research_v2_selection_authorization_1.py`: ok=false, authorized value of record retained

## Next Evaluation Window
The v2 confirmatory evaluation may proceed after **2027-01-17T22:00:00Z** when the 90-day window completes. At that point, a separate authorized session would:
1. Fetch confirmatory window data for all 14 in-scope assets
2. Run confirmatory evaluation using `src/v2_confirmatory/runner.py`
3. Verify outputs with offline verifiers
4. Produce v2 holdout report

## Authorization Note
Per `configs/research_v2_confirmatory_authorization_1.json`: at most one logical confirmatory run permitted. Requires window completion + preconditions pass + writes only to v2 confirmatory paths.