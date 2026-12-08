# LinkedIn Model Architecture (Reconciled)

## 1. LiRank (2024, `arXiv:2402.06859`)
- **Purpose:** Unified deep ranking across Feed, Jobs, and Ads CTR.
- **Architecture:** Low-Rank DCNv2 ("skinny matrices"), Residual DCN (attention + residual connections), dense gating, Multi-Task Tower (Clicks + Long Dwell dynamic percentile classifier), and native **Isotonic Calibration Layer**.

## 2. Next-Gen Feed Architecture (March 12, 2026)
- **Stage 1 — Dual-Encoder Retrieval:** LLM-generated member & content embeddings, **cosine similarity**, **InfoNCE** contrastive loss, **hard-negative sampling** (+2 hard negatives/member = **+3.6% retrieval recall**), retrieving **~2,000 candidates** from several million.
- **Stage 2 — Generative Recommender (Sequential Ranking):** **Causal-attention transformer** processing **1,000+ interleaved post-action historical interactions**, **late fusion** of contextual features, and an **MMoE prediction head with shared DCNv2 experts**.
