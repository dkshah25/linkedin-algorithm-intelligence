# Distribution Mechanism Validation

## 1. Initial In-Network Distribution
- **Evidence:** `EV-ALG-001` (`In-network (followers and connections)` 44% vs `Out-of-network` 56%).
- **Directly Observed?** Only as an aggregate 7-day percentage; real-time initial-batch sequencing was **not** observed.
- **Officially Documented?** Candidate generation from network + out-of-network pools is documented (`EV-ALG-003`).
- **Experimentally Tested?** No.
- **Alternative Explanations:** Both in-network and out-of-network candidates may be scored simultaneously from publication.
- **Unknowns:** Exact initial audience size and batching rules.

## 2. Out-of-Network Expansion
- **Evidence:** `EV-ALG-001`, `EV-ALG-002` (`2nd`/`3rd+` degree authors in Content Search).
- **Directly Observed?** Yes, both in analytics (`Out-of-network` 56%) and in `/search/results/content/`.
- **Officially Documented?** Yes (out-of-network candidate retrieval).
- **Experimentally Tested?** No.
- **Alternative Explanations:** Search/hashtag discovery rather than feed viral expansion.
- **Unknowns:** Exact threshold or score required to enter `For you` out-of-network feeds.

## 3. Dwell Time & Engagement Velocity
- **Evidence:** `EV-ALG-003` (LiRank / Feed SR).
- **Directly Observed?** No (server-side feature).
- **Officially Documented?** Yes (Dwell Time & Long Dwell binary label).
- **Experimentally Tested?** No.
- **Alternative Explanations:** High-quality posts naturally attract both longer dwell and more comments.
- **Unknowns:** Exact weight of Long Dwell vs. comments vs. reposts.
