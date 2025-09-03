# Personality Analysis & Customer Segmentation (Clustering)

## Objective
Leverage unsupervised learning to segment customers based on demographic, lifestyle, and financial data. The goal is to identify distinct customer groups to support targeted marketing, campaign optimization, and customer retention strategies.

## Dataset
- **Source**: [Customer Personality Analysis (Kaggle)](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)
- **Format**: CSV (~2,200 records, tab-separated)
- **Key Features**:
  - Demographics: Year of birth, Education, Marital Status
  - Financial: Household income, number of children/teenagers
  - Purchases: Spending on wine, meat, fish, fruits, sweets, gold
  - Engagement: Web, catalog, and store purchases; web visits per month
  - Campaign response: acceptance of marketing campaigns (Cmp1–Cmp5, Response)
  - Other: Recency (days since last purchase), Complain, Country

## Approach
- **Exploratory Data Analysis (EDA)**: explored missing values, duplicates, distributions, and feature correlations
- **Feature Engineering & Preprocessing**:
  - Dropped non-informative columns (e.g., ID)
  - Handled missing values in Income and other attributes
  - Encoded categorical features (LabelEncoder, OneHotEncoder)
  - Standardized features using StandardScaler
- **Clustering Algorithms**:
  - KMeans (baseline partitioning)
  - MiniBatchKMeans (efficient variant for large datasets)
  - DBSCAN (density-based, detects noise/outliers)
  - OPTICS (improved density-based clustering)
  - Agglomerative Clustering (hierarchical, dendrogram-based)
- **Visualization**:
- 2D scatter plots of cluster assignments
- 3D PCA projections to visualize group separation
  
## Evaluation Metrics
- **Silhouette Score** – cohesion & separation of clusters
- **Davies-Bouldin Index** – lower is better cluster separation
- **Calinski-Harabasz Index** – higher indicates better-defined clusters
- **Computation Time** – efficiency consideration

## Methods / Algorithms
- **Unsupervised learning** (clustering)
- **Partitioning methods**: KMeans, MiniBatchKMeans
- **Density-based methods**: DBSCAN, OPTICS
- **Hierarchical clustering**

## Results
- OPTICS achieved the highest Silhouette Score (1.08), indicating strong separation between clusters.
- DBSCAN showed reasonable performance but struggled with cluster density imbalance.
- Agglomerative Clustering produced hierarchical insights, useful for business segmentation.
- KMeans and MiniBatchKMeans were computationally efficient but delivered lower Silhouette Scores.

### Summary Table 

| Model             | Time (s) | Silhouette | Davies-Bouldin | Calinski-Harabasz |
| ----------------- | -------- | ---------- | -------------- | ----------------- |
| **KMeans**        | 0.0065   | 0.2616     | 1.2149         | **542.05**        |
| **DBSCAN**        | 0.1652   | 0.3022     | 2.0328         | 157.64            |
| **OPTICS**        | 1.0788   | **0.2052** | **2.4276**     | 178.67            |
| **Agglomerative** | 0.0783   | 0.2500     | 1.2443         | 521.54            |
| **MiniBatch**     | 0.0394   | 0.1930     | 1.9576         | 428.29            |

## Tools & Libraries
- **Data Handling**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Machine Learning**: scikit-learn (clustering, metrics, preprocessing)

## Key Insights / Business Value
- Clustered customer profiles can help design personalized marketing campaigns.
- Identifying high-value clusters supports strategic allocation of resources.
- Outlier detection (DBSCAN/OPTICS) highlights unusual customer behavior patterns.

### Sample Visualizations
<img width="1023" height="316" alt="image" src="https://github.com/user-attachments/assets/723271a8-0232-42e6-b983-5e016f05c75b" />


<img width="789" height="812" alt="image" src="https://github.com/user-attachments/assets/033ff952-10d5-4f8d-9bff-60bd3a006d29" />

