# Clustering practice


## Contents

- `practical4_clustering.ipynb` - Main Jupyter notebook with all exercises and explanations
- `requirements.txt` - Python dependencies

## What's Included

### 1. Synthetic Data Generation
- Creates 2D blob datasets with configurable parameters
- Visualizations of generated data

### 2. Manual K-Means Implementation
- K-Means algorithm implemented from scratch
- Convergence visualization across iterations
- Within Cluster (WC), Between Cluster (BC), and overall score computation
- Testing multiple K values (2-9)

### 3. Scikit-learn K-Means
- Optimized K-Means on larger dataset (1000 samples)
- Multiple metrics: WC, BC, Silhouette, Calinski-Harabasz
- Comparative visualizations

### 4. Agglomerative Hierarchical Clustering
- Bottom-up clustering with average linkage
- Dendrogram visualization
- Metric comparisons across K values

### 5. DBSCAN (Density-Based Clustering)
- Nearest-neighbor distance analysis for eps selection
- Multiple parameter configurations tested
- Outlier/noise detection
- Comparative visualizations

### 6. Comprehensive Analysis
- Side-by-side method comparison
- Detailed metric interpretations
- Best practice recommendations

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Launch Jupyter:
```bash
jupyter notebook practical4_clustering.ipynb
```

3. Run cells in order from top to bottom

## Key Results

- **Optimal K**: K=3 identified by all methods
- **Best metrics**: Silhouette scores 0.4-0.5, indicating reasonable clustering
- **Method comparison**: K-Means and Agglomerative perform similarly; DBSCAN offers outlier detection

## Metrics Explained

- **WC (Within Cluster)**: Lower is better - measures cluster compactness
- **BC (Between Cluster)**: Higher is better - measures cluster separation
- **Overall Score (BC/WC)**: Higher is better - balances both metrics
- **Silhouette**: Range [-1,1], higher is better - measures cluster quality
- **Calinski-Harabasz**: Higher is better - ratio of between/within dispersion

## Notes

- Manual K-Means uses 400 samples
- Scikit-learn methods use 1000 samples to demonstrate scalability
- Random seed set to 42 for reproducibility
- All visualizations are inline with interpretations
