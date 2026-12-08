# Evidence Register (Algorithm Intelligence)

| ID | Date | Target / Surface | Summary of Observation | Classification |
|---|---|---|---|---|
| EV-001 – EV-015 | 2026-12-08 | `linkedin-reverse-engineering/` | Frozen baseline: `flagship-web` RSC/SDUI (`mainFeed` pagination), Voyager GraphQL, SSE `/realtime/connect`, `For you` vs `Network` tabs, `/search/results/all/`, `/notifications/`. | VERIFIED |
| EV-ALG-001 | 2026-12-08 | `/analytics/creator/content/` (Authenticated Chrome) | Exposes `Impressions` (UTC daily Highcharts, `vs. prior 7 days`, `Cumulative`), `Discovery` split (`In-network (followers and connections)` 44% vs `Out-of-network` 56%), `Members reached`, `Export`, and `/analytics/creator/audience/`. | VERIFIED |
| EV-ALG-002 | 2026-12-08 | `/search/results/content/?keywords=software%20engineering` | Filter pills (`Posts`, `Sort by`, `Date posted`, `Content type`, `From member`, `All filters`), `2nd`/`3rd+` degree badges, `Visibility: Global`, hashtag search (`origin=HASH_TAG_FROM_FEED`), `"Are these results helpful?"` feedback. | VERIFIED |
| EV-ALG-003 | 2026-12-08 | LinkedIn Engineering / LiRank / Feed SR | Formalizes **Dwell Time** (viewport >=50% + post-click) and **Long Dwell** binary labels (format-adjusted percentile threshold) in multi-task sequence models (LiRank, Feed SR, Generative Recommenders). | PUBLICLY_DOCUMENTED |
