# Executive Summary — Operation Algorithm

This repository (`linkedin-algorithm-intelligence/`) reconstructs LinkedIn's observable content distribution, reach, search, and analytics ecosystem without modifying the frozen `linkedin-reverse-engineering/` baseline.

Key findings (`EV-ALG-001` – `EV-ALG-003`):
- **Explicit In-Network vs Out-of-Network Partitioning (`VERIFIED`):** `/analytics/creator/content/` directly exposes `Impressions` split into `In-network (followers and connections)` and `Out-of-network`, alongside `Members reached` (recorded daily in UTC).
- **Multi-Surface Discovery (`VERIFIED`):** Content reaches non-followers via `For you` (`/feed/foryou/`), Content Search (`/search/results/content/` with `2nd`/`3rd+` degree badges and 6 filter facets), and hashtag links (`origin=HASH_TAG_FROM_FEED`).
- **Dwell-Time & Sequence Modeling (`PUBLICLY_DOCUMENTED`):** LinkedIn Engineering (LiRank / Feed SR) formalizes viewport (>=50%) and post-click **Dwell Time** into format-adjusted **"Long Dwell"** binary labels.
- **No Unverified Viral Rules:** Claims like "first 60 minutes" or "10 comments trigger a wave" are rejected as unverified.
