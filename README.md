# Customer Segmentation using K-Means

K-Means clustering (k=4) implemented from scratch with NumPy, comparing five optimizers.

## Dataset
Credit Card Dataset for Clustering (Kaggle: arjunbhasin2013/ccdata), 8,950 customers and 18 columns.

## Preprocessing
- Dropped the customer ID
- Filled missing values with the median
- Applied log transform
- Standardized the features

## Results
| Optimizer | Inertia | Silhouette |
|---|---|---|
| GD | 85,335 | 0.215 |
| SGD | 85,337 | 0.215 |
| Mini-batch GD | 85,336 | 0.215 |
| RMSProp | 85,512 | 0.224 |
| Adam | 85,495 | 0.224 |

## Conclusion
GD, SGD and mini-batch GD reached the lowest inertia. RMSProp and Adam had slightly higher inertia but a better silhouette score.
