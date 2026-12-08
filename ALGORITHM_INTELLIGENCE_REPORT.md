# Algorithm Intelligence Report

1. **Subsystems Investigated:** Feed (`/feed/foryou/`, `/feed/network/`), Creator Content Analytics (`/analytics/creator/content/`), Content Search (`/search/results/content/`), Notifications (`/notifications/`), and Official LinkedIn Engineering Research (LiRank / Feed SR / Dwell Time).
2. **Verified Findings:** `EV-ALG-001` (In-network vs Out-of-network split, UTC daily impressions, `Members reached`), `EV-ALG-002` (Content Search filters, `2nd`/`3rd+` degree badges, relevance feedback), `EV-ALG-003` (Dwell Time & Long Dwell).
3. **Remaining Unknowns:** Proprietary server-side ML weights, exact decay curves, and internal candidate-pool thresholds.
4. **Confidence Assessment:** High confidence on observable surfaces, metrics, and documented ML objectives; `UNKNOWN` on proprietary weights.
