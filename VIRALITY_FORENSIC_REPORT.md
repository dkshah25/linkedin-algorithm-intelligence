# LinkedIn Virality Algorithm — Deep Forensic Investigation (Audited)

> **Audit Status:** Audited in [VIRALITY_EVIDENCE_AUDIT.md](VIRALITY_EVIDENCE_AUDIT.md) | **Schema:** [experiments/virality_tracking_schema.csv](experiments/virality_tracking_schema.csv) | **Protocol:** [EXPERIMENT_PROTOCOL.md](EXPERIMENT_PROTOCOL.md)

## 1. Audited Summary
- **VERIFIED:** `In-network` vs. `Out-of-network` impression split (`EV-ALG-001`), `Members reached` (`EV-ALG-001`), `For you` / `Network` tabs (`EV-013`), `mainFeed` RSC pagination (`EV-010`), Content Search filters & `2nd`/`3rd+` degree surfacing (`EV-ALG-002`).
- **PUBLICLY_DOCUMENTED:** Dwell Time & format-adjusted "Long Dwell" binary labels in LiRank / Feed SR (`EV-ALG-003`).
- **HYPOTHESIS (Downgraded from causal claims):** Initial-batch sequencing, multi-wave triggers, and causal reach effects of specific formats.
- **UNKNOWN:** Exact ML feature weights, universal viral thresholds, and internal suppression cutoffs.
