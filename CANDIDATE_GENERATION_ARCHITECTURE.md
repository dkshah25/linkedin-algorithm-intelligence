# Candidate Generation & Retrieval Architecture (Reconciled)

- **Historical:** **FollowFeed** (Kafka 720-partition topics, Venice, Espresso, fan-out-on-read).
- **Current (Nov 2025+):** **FishDB** (*FishDB: A Generic Retrieval Engine for Scaling LinkedIn's Feed*, Nov 17, 2025).
- **2026 Semantic Retrieval:** LLM-based dual-encoder with cosine similarity and InfoNCE + hard-negative sampling retrieving **~2,000 candidates** from several million, then passed to the causal-transformer Generative Recommender.
