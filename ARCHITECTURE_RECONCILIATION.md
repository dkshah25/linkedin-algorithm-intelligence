# Architecture Reconciliation (Historical vs. LiRank 2024 vs. Next-Gen Feed 2026)

> **Date:** 2026-12-08 | **Status:** Reconciled

| Era / System | Primary Source | Core Components | Status |
|---|---|---|---|
| **Legacy Retrieval / Indexing** | FollowFeed | Actor-verb-object indexing, Kafka (720 partitions), Venice, Espresso, fan-out-on-read | **Historical** (replaced by FishDB) |
| **FishDB (Nov 2025)** | *FishDB: A Generic Retrieval Engine for Scaling LinkedIn's Feed* (Nov 17, 2025) | Generic retrieval engine scaling LinkedIn's Feed | **Current Retrieval Engine** |
| **LiRank (2024)** | *LiRank: Industrial Large Scale Ranking Models at LinkedIn* (`arXiv:2402.06859`) | Low-Rank DCNv2, Residual DCN, dense gating, native Isotonic Calibration Layer, Long Dwell dynamic percentile classifier | **2024 Unified Ranking Framework** |
| **Next-Gen Feed (2026)** | *Engineering the Next Generation of LinkedIn's Feed* (Mar 12, 2026) & *Large Scale Retrieval...* (2026) | Dual-encoder LLM embeddings (cosine similarity, InfoNCE, hard-negative sampling: +3.6% recall, ~2,000 candidates) -> Causal Transformer (1,000+ interleaved post-action interactions) -> Late Fusion -> MMoE head with shared DCNv2 experts | **2026 Feed Architecture** |
