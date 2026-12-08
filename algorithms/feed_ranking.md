# Feed Ranking Signals & Architecture

> **Evidence:** `EV-006`, `EV-010`, `EV-013`, `EV-ALG-003`

| Signal | Classification | Basis |
|---|---|---|
| Dwell Time (Viewport >=50% & Post-Click) | `PUBLICLY_DOCUMENTED` | LinkedIn Engineering / LiRank (`EV-ALG-003`) |
| "Long Dwell" Format-Adjusted Binary Label | `PUBLICLY_DOCUMENTED` | LiRank / Feed SR (`EV-ALG-003`) |
| Sequence of Past Member Interactions | `PUBLICLY_DOCUMENTED` | Feed SR / Generative Recommenders (`EV-ALG-003`) |
| `For you` vs `Network` Segmentation | `VERIFIED` | `/feed/foryou/` vs `/feed/network/` (`EV-013`) |
| `Sort by: Top` | `VERIFIED` | Feed header control (`EV-006`, `EV-013`) |
| Exact Feature Weights & Decay Curves | `UNKNOWN` | Proprietary server-side models |
