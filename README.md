# Peoject-3-Customer-Segmentation-Analysis
etail Customer Segmentation (RFM & Clustering Analysis) – Step by Step

1. Data Loading

Imported libraries: Pandas, NumPy, Seaborn, Matplotlib, and Scikit-learn for data analysis, scaling, and clustering.

Loaded the Online Retail dataset containing invoice details such as InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, and Country.

2. Data Cleaning

Removed records with missing CustomerID values, as these were necessary for customer-level aggregation.

Filtered out negative or zero Quantity and UnitPrice values to exclude returns and invalid transactions.

Created a new feature TotalPrice = Quantity × UnitPrice to calculate total spending per transaction.

Converted InvoiceDate to datetime format for time-based operations.

3. Exploratory Data Analysis (EDA)

Generated summary statistics (count, mean, std, etc.) for key variables.

Plotted correlation heatmaps for Quantity, UnitPrice, and TotalPrice to understand relationships between features.

Observed that total spending and quantity were moderately correlated.

4. RFM Feature Engineering

Used the latest transaction date as a reference point to calculate Recency (days since last purchase).

Computed Frequency as the number of unique invoices per customer.

Calculated Monetary value as the total amount spent by each customer.

Created a new RFM DataFrame with these three metrics for each unique customer.

5. RFM Data Summary

Analysed RFM distribution to understand customer behaviour:

Recency: Ranged from 0 to nearly 700 days.

Frequency: Ranged from 1 to over 200 transactions.

Monetary: Ranged from £3.75 to over £280,000.

These variations indicated a highly diverse customer base, ideal for segmentation.

6. Feature Scaling

Standardised Recency, Frequency, and Monetary using StandardScaler to normalise the data before clustering.

Ensured all features had equal weight in distance-based clustering algorithms.

7. Clustering Models
a. K-Means Clustering

Tested cluster sizes (k=2 to 6).

Selected optimal k using Silhouette Score for model quality.

Assigned customers to clusters labelled KMeans_Cluster.

b. Hierarchical Clustering (Agglomerative)

Applied hierarchical clustering using the same scaled features.

Visualised relationships between clusters using dendrograms.

Created cluster labels Hierarchical_Cluster.

c. DBSCAN (Density-Based Spatial Clustering)

Applied DBSCAN with eps=1.5 and min_samples=5.

Identified core and noise points, producing flexible cluster shapes without needing to predefine cluster count.

8. Dimensionality Reduction for Visualisation

Used PCA (Principal Component Analysis) to reduce RFM features to two dimensions (PCA1, PCA2).

Plotted scatter plots for each model:

K-Means: Clear segmentation by spending and frequency.

Hierarchical: Similar groups with subtle overlap.

DBSCAN: Highlighted dense customer groups and outliers.

9. Cluster Profiling and Comparison

Calculated mean Recency, Frequency, and Monetary values for each cluster.

Compared K-Means, Hierarchical, and DBSCAN side-by-side:

Cluster 0: Inactive or low-value customers (high recency, low frequency).

Cluster 1: Loyal and high-value customers (low recency, high frequency, high monetary).

Cluster 2: New or mid-tier customers (moderate values).

Visualised average RFM metrics per cluster using bar charts for model comparison.

10. Insights and Business Application

K-Means produced the most interpretable and balanced clusters.

Findings supported targeted marketing strategies:

Reward loyal, high-spending customers.

Re-engage inactive customers with promotions.

Offer personalised incentives based on cluster behaviour.

This segmentation framework can be integrated into CRM systems for automated customer scoring and campaign targeting.

11. Tools and Libraries Used

Languages & Libraries: Python (Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn)

Clustering Algorithms: K-Means, DBSCAN, Agglomerative Clustering

Visualisation: PCA scatter plots, heatmaps, and bar charts

Evaluation Metrics: Silhouette Score and average RFM statistics

Outcome:
The project successfully identified distinct customer groups, enabling data-driven decision-making for marketing, retention, and sales strategy. It demonstrated how RFM analysis combined with unsupervised learning can enhance business understanding of customer value and behaviour.
