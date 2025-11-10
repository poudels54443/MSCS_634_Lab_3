# Name: Safal Poudel
# Course : Advanced Big Data and Data Mining
# Instructor : Prof. Satish Penmatsa
# Wine Clustering Lab

## Purpose
This lab compares **K-Means** and **K-Medoids** clustering on the Wine dataset from sklearn. The data is standardized. Clusters are evaluated with **Silhouette Score** and **Adjusted Rand Index (ARI)**. Side-by-side PCA plots are used to visualize results.

## Key Insights
On this dataset, K-Means typically produces slightly higher Silhouette and ARI than K-Medoids. K-Means uses mean-based centers and often finds tighter, round clusters. K-Medoids is more robust to outliers because it selects real samples as centers. Visual differences appear in how cluster centers are placed and how borders are drawn in the PCA view.

## Challenges and Decisions
- **Standardization** was required so features contribute on a similar scale.  
- **K-Medoids** was implemented with a simple PAM-style algorithm to avoid extra dependencies, which is slower than K-Means but acceptable for a small dataset like Wine.  
- **PCA** was used only for plotting; metrics were computed on standardized features to keep evaluation consistent.

## How to Run
1. Open `wine_clustering_lab.ipynb` in Jupyter or Google Collab.  
2. Run all cells.  


