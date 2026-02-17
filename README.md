
# Customer Segmentation with Clustering (RFM)

## Project Description
This project performs customer segmentation based on purchasing behavior, using real transactional data from the retail sector.  
The objective is to identify groups of customers with similar patterns through unsupervised clustering techniques, with a clear focus on business-oriented data science.

RFM variables (Recency, Frequency, Monetary) are used along with two clustering algorithms:
- K-Means: for interpretable customer segmentation.
- DBSCAN: to identify atypical customers and validate the results.

---

## Dataset
- Source: UCI Machine Learning Repository / Kaggle  
- Link: https://archive.ics.uci.edu/dataset/352/online+retail 
- Name: Online Retail Dataset  
- Period: 2010 – 2011  
- Description: Real transactions from a UK-based online retail store.

Main variables:
- `InvoiceNo`: Invoice number  
- `InvoiceDate`: Purchase date  
- `CustomerID`: Customer identifier  
- `Quantity`: Quantity purchased  
- `UnitPrice`: Unit price  
- `Country`: Country  

---

## Methodology

### 1. Data Cleaning
- Removal of transactions without `CustomerID`.
- Exclusion of canceled invoices.
- Removal of invalid prices or quantities.

### 2. Feature Engineering (RFM)
The following customer-level metrics are constructed:
- Recency: Days since the last purchase.
- Frequency: Number of purchases made.
- Monetary: Total accumulated spending.

### 3. Scaling
- RobustScaler is used to reduce the influence of outliers, given the strong skewness of the variables.

### 4. K-Means Clustering
- Selection of the optimal number of clusters using:
  - Elbow method
  - Silhouette Score
- Final segmentation into 4 clusters, interpretable from a business perspective.

### 5. DBSCAN
- Density-based clustering.
- Explicit identification of atypical customers (noise).
- Validation of small clusters detected by K-Means.

---

## Results

### Identified Segments (K-Means)
- Inactive / low-value customers
- Active customers
- High-value loyal customers
- VIP customers

### Key Findings
- Most customers contribute low individual value.
- A very small minority concentrates a large share of total revenue.
- DBSCAN confirms that small clusters correspond to customers with exceptional behavior rather than data errors.

---

## Conclusions
This project demonstrates how clustering techniques can be applied to transform real transactional data into actionable insights, combining:
- Domain-driven feature engineering.
- Appropriate algorithm selection.
- Clear, business-oriented interpretation.

---

## Limitations
- No demographic variables are included.
- DBSCAN parameters were selected in an exploratory manner.
- The analysis does not evaluate changes in customer behavior over time.

---

## Next Steps
- Explore HDBSCAN for variable-density clustering.
- Analyze the temporal evolution of customer behavior.
- Integrate the segmentation into marketing or churn use cases.
- Compare results with probabilistic models such as GMM.

---

## Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib

---

**Immani Trejo**  
Data Science | Analytics | IT Background  
Experience in data analysis, applied statistics, and Python-based modeling.

---

⭐ **Recruiter Note**  
This project segments more than 4,300 real customers using unsupervised clustering techniques (RFM, K-Means, and DBSCAN), identifying inactive, active, and high-value VIP customers, and demonstrating the ability to transform transactional data into actionable insights for business decision-making.
