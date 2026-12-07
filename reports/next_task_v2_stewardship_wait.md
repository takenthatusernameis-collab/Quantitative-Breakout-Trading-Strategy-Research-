# Task for Next Agent: v2 Confirmatory Window Stewardship Wait

## Objective

Continue stewardship-only monitoring of the v2 confirmatory window. No research work is authorized until the window ends.

## Context

- v2 confirmatory window started `2026-10-19T22:00:00Z`, requires 2,160 closed hourly candles (90 days).
- Earliest end `2027-01-17T22:00:00Z` (~41 days remaining as of 2026-12-07).
- v2 evaluation NOT STARTED (window not complete).
- Holdout/confirmatory evaluation date-gated until `2027-01-20T02:00:00Z`.
- Verifier `scripts/verify_research_v6_spec.py` exits rc=1 with 4 documented code-hash constraint exceptions (stable; do not remediate without authorization).
- Acceptance suite 48/48 passed (rc=0).
- BRAIN-001 RESOLVED_VERIFIED.

## Required Work

1. Re-verify drift: HEAD, working tree clean, remote HEAD equals local.
2. Run verifier (`python3 scripts/verify_research_v6_spec.py`) — expect rc=1 with 4 documented exceptions.
3. Run acceptance suite (`python3 -m pytest tests/test_v6_confirmatory.py tests/test_v6_readiness_preflight.py`) — expect 48/48.
4. Append a new `## Latest — ...` entry to `research_state/agent_handoff.md` with timestamp, HEAD, drift delta, and status.
5. Do NOT start v2 research/evaluation; do NOT read confirmatory-window candles; do NOT modify v1/v2 artifacts.

## Constraints

- No v2 research work authorized until window ends (`2027-01-17T22:00:00Z`).
- No commit unless explicitly requested.
- Verifier exceptions are documented and stable; do not remediate without authorization.

## Expected Outputs

- Updated `research_state/agent_handoff.md` with new stewardship entry.
- No other file changes.
