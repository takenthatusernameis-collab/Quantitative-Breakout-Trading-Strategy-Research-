# Next Agent Task

Stewardship cycle completed at 2026-12-31T09:26:41Z.
HEAD: 8cdcf012bdfe2e8982a04421e64f17acce2694ce (branch main, tree clean, up to date with origin/main).
No code changes. No commit.

Five offline verifiers run from repo root via scripts/. All exit 1 with pre-existing failure signatures; no new regressions. Evidence: research_state/stewardship_20261231/.

1. verify_v2_confirmatory_path.py — exit 1. Failures: hashed source tree digest mismatch (recorded 3e8e4169..., recomputed 8cd17522...); authorization does not record live hashed-set digest; recorded run code identity not composite of two digests; v1 artifact research/candidate_manifest_v2.json sha256 mismatch; frozen v2 artifact research/universe_manifest_v2.json hash mismatch; v1 campaign authorization code hash changed.
2. verify_v2_confirmatory_runbook_1.py — exit 1. Failures: runbook does not bind live hashed-set digest; runbook does not bind composite run identity of live tree; candidate_manifest_v2.json sha256 mismatch; universe_manifest_v2.json hash mismatch.
3. verify_research_v6_spec.py — exit 1. Failures: identity source v2 manifest hash mismatch; identity source v2 file sha256 mismatch; recorded hashed-set canonical digest mismatch; recorded authorized ordered code hash not value of record in campaign_authorization.json.
4. v6_readiness_preflight.py — exit 1. Blockers: confirmatory_scope_contract BLOCKED_PROTOCOL_CONFLICT; confirmatory_retrieval_contract BLOCKED_PROTOCOL_CONFLICT; confirmatory_runner BLOCKED_ENGINEERING (src/v6_confirmatory absent); selected_configurations_manifest BLOCKED_EXTERNAL; confirmatory_authorization NOT_AUTHORIZED; confirmatory_benchmark BLOCKED_EXTERNAL.
5. verify_research_v2_selection_authorization_1.py — exit 1. Failures: authorization not bound to v2 universe manifest; authorized hashed-set digest mismatch; recorded run code identity does not recompute; authorized value of record not authorized v1 code hash; execution path does not accept authorization (No module named 'numpy'); candidate_manifest_v2.json sha256 mismatch.

All four next-task copies (NEXT_AGENT_TASK.md, NEXT_TASK.md, research_state/next_agent_task.md, research_state/next_task.md) are byte-identical.

Next agent's task: repeat this stewardship cycle at the next HEAD — re-verify at current HEAD, run the same five offline verifiers, diff failure signatures against research_state/stewardship_20261231/ baseline, confirm unchanged with no new regressions, keep all four next-task copies byte-identical, no code changes, no commit.
