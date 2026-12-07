Wait for v2 confirmatory window to complete (earliest end `2027-01-17T22:00:00Z`, requires 2160 closed hourly candles from window start `2026-10-19T22:00:00Z`). Current date 2026-12-07 (~41 days remaining; window not complete). No v2 research work is authorized until the window ends.

Each stewardship cycle:
1. Verify drift delta: `git rev-parse HEAD` == `git ls-remote origin main`, working tree clean, remote HEAD equals local. (HEAD currently `0e585a628185c15b2b9be19aa2f2dd445f55c567`.)
2. Re-run the offline verifier `scripts/verify_research_v6_spec.py` (expect rc=1 with the 4 stable documented code-hash exceptions; do NOT remediate without authorization).
3. Re-run the acceptance suite `pytest tests/test_v6_confirmatory.py tests/test_v6_readiness_preflight.py` (expect 48/48, rc=0).
4. Confirm BRAIN-001 RESOLVED_VERIFIED (`research/data_manifest.json` provenance_ok:true, data_min_history_ok:true) and authorization state intact (`research_state/campaign_authorization.json` authorized:true).
5. Confirm holdout/confirmatory evaluation remains date-gated until `2027-01-20T02:00:00Z` and NOT started (`research/holdout_campaign_result.json` absent).
6. Update `.kilo/handoff.md` and `research_state/agent_handoff.md` with a new byte-identical "Latest" entry recording the cycle result; do not commit unless authorized.

When the window ends (after `2027-01-17T22:00:00Z`), execute the single authorized v2 confirmatory run per `configs/research_v2_confirmatory_authorization_1.json`: readiness probe, single retrieval of the 14 in-scope assets, hash verification, evaluation with frozen configurations bound to `research/v2_selected_configurations_manifest.json`, write the eight authorized outputs, then run `scripts/verify_v2_confirmatory_path.py`, `scripts/verify_v2_confirmatory_protocol.py`, `scripts/verify_v2_confirmatory_runbook_1.py` and the full test suite.