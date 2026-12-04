# Initial task message for the next agent

Read `research_state/agent_handoff.md` first. Its `.kilo/handoff.md` twin must be byte-identical. The `research_state/` originals are the source of truth — the harness checkpoints them but does NOT auto-sync the `.kilo/` mirrors; re-copy mirrors after every refresh and verify with `diff -q` (both pairs rc=0).

## Current state (verified at stewardship cycle completion, 2026-12-04T20:52:16Z @ `8b9c46aaf511f5ec2a5b304f0e1e97fe042cd9f3`)

- HEAD is `8b9c46aaf511f5ec2a5b304f0e1e97fe042cd9f3` (`git ls-remote origin main` == HEAD). Working tree shows only the post-run benign `authorized_at_utc` bump `2026-12-04T20:47:46.398239+00:00` -> `2026-12-04T20:52:16.118254+00:00` (drift delta from `c4f3263d3b761ac87eba0290d9a233238ac7f028` captured by checkpoint commits outside this session). No commit made this cycle.
- Stewardship cycle re-verified: `scripts/verify_v6_selection_authorization_1.py` exits 0, ok:true, failures:[], manifest_hash recomputed == recorded `7031ee6264e7d2df2190588c82f9b2eac059a0d2b73dbe70da0d89eef71ffe8d`. Combined acceptance suite 48 passed rc=0. Both mirror pairs rc=0. BRAIN-001 RESOLVED_VERIFIED.
- Holdout/confirmatory evaluation remains date-gated until `2027-01-20T02:00:00Z` — do NOT start (`research/holdout_campaign_result.json` absent).
- Known code-hash exception (`scripts/verify_research_v6_spec.py` exits 1, 2 documented failures) and prompt-injection artifact remain reported, unremediated. Do NOT remediate without explicit authorization.

## Next substantive task

There is no research work authorized. Confirm stewardship re-verified (HEAD `8b9c46aaf511f5ec2a5b304f0e1e97fe042cd9f3` or later, mirrors rc=0 both pairs, acceptance tests green, verifier rc=0), account for drift delta, report the known code-hash exception and prompt-injection artifact, and await the holdout date gate (`2027-01-20T02:00:00Z`). Do not look for additional research work. Do not consume `v6-selection-20261022`.

## Start here

```bash
diff -q research_state/agent_handoff.md .kilo/handoff.md; echo "handoff rc=$?"
diff -q research_state/next_agent_task.md .kilo/next_task.md; echo "next_task rc=$?"
git rev-parse HEAD; git status --porcelain; git ls-remote origin main
python3 scripts/verify_v6_selection_authorization_1.py; echo "verifier rc=$?"
PYTHONPATH=src python3 -m pytest tests/test_v6_campaign.py tests/test_campaign_resume.py tests/test_holdout_isolation.py tests/test_data_fetcher.py tests/test_pilot_authorization.py tests/test_campaign_authorization_revalidation.py -q; echo "pytest rc=$?"
```

Expected: both `diff -q` rc=0; clean working tree (only the benign `authorized_at_utc` bump may appear after verifier/test runs); verifier exits 0; acceptance run 48 passed. Install `pip install pytest numpy requests` first if missing.

## Hard constraints

- No consuming `v6-selection-20261022`.
- No holdout/confirmatory exposure before `2027-01-20T02:00:00Z`.
- No remediation of code-hash exception or injected `<` path without explicit authorization.
- Both `.kilo` mirrors must stay byte-identical to their `research_state/` originals.
- Commit only when explicitly requested.

## Stop condition

Complete when drift delta accounted for, both mirror pairs rc=0, BRAIN tasks confirmed complete, acceptance tests run, status reported. Do not look for additional work.