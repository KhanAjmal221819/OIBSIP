# Customer Segmentation Analysis

## Project Overview
This project performs customer segmentation using the Online Retail dataset. K-Means clustering is applied to group customers based on their purchasing behaviour using RFM analysis.

## Dataset
- Source: Kaggle – E-Commerce Data
- File: `data.csv`
- Original records: 541,909
- Records after cleaning: 392,692

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Steps
1. Load and inspect the dataset.
2. Handle missing values, duplicates, and inconsistent records.
3. Calculate customer purchase metrics.
4. Perform RFM feature selection (Recency, Frequency, Monetary).
5. Standardize features using StandardScaler.
6. Determine the optimal number of clusters using the Elbow Method.
7. Apply K-Means clustering.
8. Visualize customer clusters using scatter plots.
9. Profile customer segments.
10. Visualize the number of customers in each cluster.
11. Provide marketing recommendations for each segment.

## Results
- Total customers analyzed: 4,338
- Number of clusters: 4

### Customer Segments
- Cluster 0: Regular or occasional customers.
- Cluster 1: At-risk or inactive customers.
- Cluster 2: Very high-value and highly active customers.
- Cluster 3: High-value and frequent customers.

## Visualizations
All generated graphs are saved in the `Visualization` folder.

## Conclusion
K-Means clustering successfully divided customers into four segments based on their purchasing behaviour. These segments can help businesses improve customer retention, engagement, and targeted marketing strategies.