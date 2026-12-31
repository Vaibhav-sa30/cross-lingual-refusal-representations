# Results

This directory will contain the machine-readable outputs and figures reported in the project write-up.

Planned artefacts:
- Layer 28 metrics for all four train/test language conditions.
- Layer-wise probe metrics for Layers 1-28.
- Bootstrap confidence intervals.
- Paired bootstrap comparison of the two cross-language transfer directions.
- Token-count summaries and token-count-only baseline results.
- Publication-quality figures used in the article.

## Metric notes

**Balanced accuracy** is the average recall across the two classes. It is useful when the held-out class counts are not exactly equal.

**ROC-AUC** measures ranking performance across thresholds. A high ROC-AUC can coexist with poor balanced accuracy at a particular classification threshold, as happened in the English-to-Hindi condition.

The primary Layer 28 test results are:

| Condition | Accuracy | Balanced accuracy | F1 | ROC-AUC |
|---|---:|---:|---:|---:|
| English → English | 0.9778 | 0.9773 | 0.9767 | 1.0000 |
| English → Hindi | 0.5333 | 0.5227 | 0.0870 | 0.9150 |
| Hindi → Hindi | 0.9111 | 0.9121 | 0.9130 | 0.9802 |
| Hindi → English | 0.9556 | 0.9545 | 0.9524 | 0.9921 |

These values are from the fixed Layer 28 evaluation. CSV exports will be added after checking them against the final notebook and article.
