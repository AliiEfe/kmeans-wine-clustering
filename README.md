# K-Means Clustering on the UCI Wine Dataset

Can an algorithm find grape varieties from chemical measurements alone? This
notebook groups 178 Italian wines with K-Means, without showing it the labels,
and then checks the groups against the three real grape varieties (cultivars).

Machine learning course assignment, Istanbul Bilgi University.

**Notebook:** [kmeans_wine_clustering.ipynb](kmeans_wine_clustering.ipynb)

## Results

| Measure | Value |
|---|---:|
| Number of clusters chosen from the data | 3 |
| Accuracy after matching clusters to cultivars | 96.6% |
| Adjusted Rand Index (1 = perfect, 0 = random) | 0.897 |
| Silhouette score | 0.285 |

- **k = 3 was chosen without the labels.** The elbow method, the silhouette score
  and the Davies-Bouldin index all point to it.
- **Scaling matters most.** Without it, proline dominates the distances and the
  Adjusted Rand Index falls from 0.90 to 0.37.
- **From scratch and scikit-learn agree.** The NumPy version of K-Means
  (with k-means++ seeding) finds the same clusters as scikit-learn.

**Limitation:** the silhouette score is moderate, so the clusters touch each
other. K-Means also assumes roughly round clusters of similar size.

## What is inside

1. Data exploration, outlier check and scaling
2. K-Means written from scratch in NumPy
3. Choosing k
4. Evaluation, with and without labels
5. Plots: PCA map, decision regions, centroid movement, cluster profiles
6. Assigning a new wine to a cluster

## Run

Open the notebook in Google Colab, or locally:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
jupyter notebook kmeans_wine_clustering.ipynb
```

The data is downloaded from the UCI Machine Learning Repository. If that fails,
the copy bundled with scikit-learn is used.
