# Virality Evidence Audit

> **Target:** `VIRALITY_FORENSIC_REPORT.md`  
> **Date:** 2026-12-08

## 1. Claim-by-Claim Validation

| Claim in `VIRALITY_FORENSIC_REPORT.md` | Original Evidence | Audit Result & Confidence Adjustment |
|---|---|---|
| `In-network` vs. `Out-of-network` impression split is exposed | `EV-ALG-001` | **CONFIRMED (`VERIFIED`)** — Directly observed on `/analytics/creator/content/`. |
| `For you` vs. `Network` feed modes & `mainFeed` RSC pagination | `EV-010`, `EV-013` | **CONFIRMED (`VERIFIED`)** — Directly observed in authenticated Chrome. |
| Dwell Time & "Long Dwell" binary labels in LiRank / Feed SR | `EV-ALG-003` | **CONFIRMED (`PUBLICLY_DOCUMENTED`)** — Published by LinkedIn Engineering. |
| "Initial impressions are served to In-network" | `EV-ALG-001` | **DOWNGRADED (`HYPOTHESIS`)** — `/analytics/creator/content/` shows *aggregate* 7-day `In-network` vs. `Out-of-network` %, not real-time initial-batch order. |
| "Optimize for Long Dwell -> maximizes reach" | `EV-ALG-003` | **DOWNGRADED (`HYPOTHESIS`)** — Long Dwell is a documented ranking label, but no controlled experiment here proved causal reach increase. |

## 2. Analytics Metrics vs. Ranking Signals
- **VERIFIED:** `Impressions`, `Members reached`, `In-network %`, and `Out-of-network %` are **analytics outputs**, not proven ranking inputs.
