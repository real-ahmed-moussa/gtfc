# Model Results

Original results from the published analysis. Metrics are reported as obtained; do not re-run models to replace these values.

## Unconstrained Clustering (Natural Structure)

| Method | Configuration | Silhouette Width | Adjusted Rand Index |
|---|---|---|---|
| K-Means | k = 2 (natural optimum) | 0.45 | 0.19 |
| Hierarchical — Ward's | Optimal k (unconstrained) | 0.402 | 0.15 |
| Hierarchical — Complete Linkage | Optimal k (unconstrained) | 0.407 | 0.03 |
| GMM (VEV covariance, mclust) | 5 clusters (BIC-selected) | — | 0.15 |

## Semi-Supervised Evaluation (Forced k = 6)

| Method | Misclassification Rate |
|---|---|
| K-Means (k = 6) | 0.57 |
| GMM (k = 6) | 0.66 |

## Key Finding

All three methods identify **k = 2** as the dominant natural partition, cleanly separating headlamp glass (Type 7) from all other types. Forcing six clusters to match the known taxonomy degrades performance substantially, reflecting genuine chemical overlap between the remaining five categories rather than algorithmic failure.
