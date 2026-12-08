# Production Serving Architecture (Reconciled)

- **Retrieval Infrastructure:** **FishDB** (Nov 2025, replacing legacy FollowFeed).
- **Inference:** Custom GPU infrastructure with optimized CUDA kernels for causal-transformer sequence inference (1,000+ interactions) and <50ms dual-encoder ANN retrieval (~2,000 candidates).
- **Client Delivery (`VERIFIED`, `EV-010`):** `flagship-web` streams ranked feed items via `POST /flagship-web/rsc-action/actions/pagination?sduiid=com.linkedin.sdui.pagers.feed.mainFeed` (`application/octet-stream` React Flight).
