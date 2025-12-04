# Wine Clustering Analysis

## Project Overview
This project performs customer segmentation on wine data using clustering algorithms. The analysis compares two approaches: K-Means clustering with PCA dimensionality reduction and DBSCAN density-based clustering to identify meaningful market segments.

## Project Structure

wine-clustering-analysis/
│
├── src/
│ ├── EDA.ipynb
│ ├── dimensionality_reduction.ipynb
│ └── clustering.ipynb
│
├── requirements.txt
└── README.md


## Methodology

### 1. Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Feature analysis and correlation studies
- Statistical summary of wine characteristics
- Quality distribution analysis

### 2. Dimensionality Reduction
- Principal Component Analysis (PCA) implementation
- Variance explained analysis
- Feature space comparison: PCA vs. original features
- Optimal component selection

### 3. Clustering Analysis

#### K-Means with PCA
- Optimal cluster determination (K=4 selected)
- Silhouette score validation (0.415 - fair separation)
- Quality-based segmentation patterns identified

#### DBSCAN
- Density-based clustering with ε=1.852
- Automatic cluster discovery (5 clusters found)
- Noise identification (5.7% of data)
- Natural density structure analysis

## Key Findings

### K-Means Results (Recommended Approach)
- **4 balanced segments**: 42.9%, 32.0%, 15.4%, 9.8% distribution
- **Quality differentiation**: Clusters show clear quality preferences
- **Fair separation**: Silhouette score of 0.415
- **Actionable segments**: Balanced sizes suitable for marketing strategies

### DBSCAN Results
- **Natural density structure**: One dominant cluster (72.2%)
- **Outlier detection**: 5.7% of wines identified as noise
- **Automatic clustering**: 5 clusters discovered from data
- **Density-based**: Reflects actual data distribution patterns

### Comparative Insights
- K-Means provides better balanced, actionable segments
- DBSCAN excels at outlier identification
- Quality levels are primary differentiators in wine segmentation
- PCA transformation improves clustering stability

