# Quantitative Experiment Protocol

1. **Longitudinal Windows:** Measure each post at `1h`, `6h`, `24h`, `72h`, and `7d` (`168h`) in UTC.
2. **Sample Size & Trials:** Minimum $n \ge 10$ paired trials per condition (e.g., 10 with external link vs. 10 without) to account for high-variance social-media reach distributions.
3. **Confounding Variables:** Control for `follower_count_at_pub`, day-of-week/hour-of-day (UTC), `topic_category`, and `word_count`.
4. **Statistical Methods:** Use non-parametric tests (Mann-Whitney U), bootstrap confidence intervals for median `out_of_network_impressions`, and Spearman rank correlation between early (`1h`/`6h`) engagement and `7d` reach. Do not claim causation from observational correlation.
