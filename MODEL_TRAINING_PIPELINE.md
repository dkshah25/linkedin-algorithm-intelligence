# Model Training Pipeline (`PUBLICLY_DOCUMENTED`)

- **Labels:** Explicit engagement (clicks, reactions, comments, reshares) + implicit **Long Dwell** binary labels (context-dependent dynamic percentile threshold, `arXiv:2402.06859`).
- **Multi-Task & End-to-End Calibration:** LiRank co-trains an **Isotonic Calibration Layer** natively inside the neural network.
- **Sequence Training:** Feed SR trains on >1,000 ordered member interactions, distinguishing passive (skip, long dwell) from active (like, comment, reshare) events.
- **Online Evaluation:** A/B testing measured +2.10% session time spent and +3.52% active interactions for Feed SR over DCNv2.
