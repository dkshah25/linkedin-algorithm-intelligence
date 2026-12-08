# Operation Black Box — Final Report (Reconciled)

> **Status:** Reconciled (Historical vs. LiRank 2024 vs. Next-Gen Feed 2026)  
> **See:** [ARCHITECTURE_RECONCILIATION.md](ARCHITECTURE_RECONCILIATION.md), [LINKEDIN_MODEL_ARCHITECTURE.md](LINKEDIN_MODEL_ARCHITECTURE.md), [RANKING_MATHEMATICS.md](RANKING_MATHEMATICS.md), [UNKNOWN_INTERNALS_REGISTER.md](UNKNOWN_INTERNALS_REGISTER.md).

- **Historical:** FollowFeed (Kafka/Venice/Espresso).
- **2024 Ranking Framework:** LiRank (`arXiv:2402.06859`) — Low-Rank DCNv2, Residual DCN, native Isotonic Calibration, Long Dwell.
- **2025–2026 Feed System:** **FishDB** retrieval + **LLM Dual-Encoder** (cosine similarity, InfoNCE, hard-negative sampling, ~2,000 candidates) + **Generative Recommender** (causal transformer over 1,000+ interleaved post-action interactions, late fusion, MMoE with shared DCNv2 experts).
- **Unknowns:** Exact production task weights ($w_k$), decay curves, and suppression thresholds remain `UNKNOWN`.
