# Ranking Mathematics (Reconciled)

1. **2026 Dual-Encoder Retrieval (`PUBLICLY_DOCUMENTED`):**
   - Similarity: $\text{sim}(u, i) = \cos(\mathbf{e}_u, \mathbf{e}_i)$
   - Training Objective: **InfoNCE** contrastive loss with **hard-negative sampling** (+2 hard negatives/member $\rightarrow$ +3.6% recall).
2. **2024 LiRank Long Dwell Label (`PUBLICLY_DOCUMENTED`, `arXiv:2402.06859`):**
   - $y_{\text{long\_dwell}} = \mathbb{I}\big(t_{\text{dwell}} > \tau_{\text{percentile}}(\text{position}, \text{content\_type})\big)$
3. **2026 Generative Recommender Head (`PUBLICLY_DOCUMENTED`):**
   - **MMoE (Multi-gate Mixture-of-Experts)** with **shared DCNv2 experts** after **late fusion** of contextual features.
4. **Proprietary Score Combination (`UNKNOWN`):**
   - Exact task weights ($w_k$), freshness decay curves, and negative-feedback multipliers are **not** publicly disclosed.
