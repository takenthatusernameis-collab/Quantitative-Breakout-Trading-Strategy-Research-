# Next Agent Task — Stewardship Cycle

**Recorded:** 2026-12-09T15:12:11Z
**HEAD:** `d3057559814a8ed82ea47b3ef66c8c9853309e10` (matches remote; working tree clean at verification; prior recorded HEAD `32832a8fe74c88ac88b9c40fae2641b3884b93f1` was stale)

## Current State

- **v2 confirmatory window in progress** — started 2026-10-19T22:00:00Z
- **Earliest window end:** 2027-01-17T22:00:00Z (~39 days remaining)
- **Evaluation target:** 2027-01-20T02:00:00Z
- **14 in-scope assets** (ADAUSDT, AVAXUSDT, BNBUSDT, DOGEUSDT, ETHUSDT, HBARUSDT, LTCUSDT, NEARUSDT, SOLUSDT, SUIUSDT, UNIUSDT, XLMUSDT, XRPUSDT, ZECUSDT)
- **4 out-of-scope assets** (BCHUSDT, BTCUSDT, LINKUSDT, TRXUSDT — reported, not dropped)

## Offline Verifier Status (all stable, documented failures)

| Verifier | Status | Notes |
|---|---|---|
| `verify_v2_confirmatory_path.py` | rc=1 | Source tree canonical digest drift; v1/v2 manifest hash mismatches |
| `verify_v2_confirmatory_runbook_1.py` | rc=1 | Runbook doesn't bind live hashed-set digest |
| `verify_research_v6_spec.py` | rc=1 | 4 documented code-hash exceptions |
| `v6_readiness_preflight.py` | rc=1 | evaluation_eligible=false (blocker_count=6) |
| `verify_research_v2_selection_authorization_1.py` | rc=1 | Authorized value of record retained |

## Key Blockers for v6 (preflight)

1. Confirmatory protocol doesn't define selected config per asset
2. Runbook pagination insufficient (2160 candles need ≥3 pages)
3. No confirmatory runner at `src/v6_confirmatory/`
4. Selected configurations manifest not published
5. Confirmatory authorization not published
6. Confirmatory benchmark series not published

## BRAIN-001

**RESOLVED_VERIFIED** — no action needed.

## Authorization Status

- **v2 confirmatory evaluation:** Authorized (single logical run) by `configs/research_v2_confirmatory_authorization_1.json` — requires window completion first.
- **v2 research work:** NOT authorized.
- **v6 selection/confirmatory:** NOT authorized — prerequisites incomplete.

## Next Agent Instructions

**Do not run any v2 or v6 research code.** The only authorized recurring work is the stewardship cycle:

1. **Run offline verifiers** (read-only, no provider calls):
   ```bash
   python3 scripts/verify_v2_confirmatory_path.py
   python3 scripts/verify_v2_confirmatory_runbook_1.py
   python3 scripts/verify_research_v6_spec.py
   python3 scripts/v6_readiness_preflight.py
   python3 scripts/verify_research_v2_selection_authorization_1.py
   ```

2. **Check git state:**
   ```bash
   git rev-parse HEAD
   git ls-remote origin main
   git status
   ```

3. **Update `research_state/agent_handoff.md`** with a new "Latest" entry at the top, following the existing format. Account for any drift delta if `git rev-parse HEAD` ≠ prior recorded HEAD.

4. **Update `research_state/next_task.md`** (this file) with current state for the subsequent agent.

5. **Do not commit.** The handoff/next-task updates are the deliverable; no new commit is made during stewardship cycles.

## When the v2 Window Completes (after 2027-01-17T22:00:00Z)

The next *authorized* research task will be the confirmatory evaluation per `handoff_v2_confirmatory_ready.md`:
1. Fetch confirmatory window data for 14 in-scope assets (1h candles, 2026-10-19T22:00:00Z → 2027-01-17T22:00:00Z)
2. Run evaluation via `v2_confirmatory.runner.run_confirmatory`
3. Verify with offline verifiers
4. Produce v2 holdout report

Until then: stewardship cycles only.