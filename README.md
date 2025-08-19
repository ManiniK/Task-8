# Task 8: Clustering with K-Means
## Objective
Perform unsupervised clustering on the **Mall Customers** dataset using **K-Means**, identify the optimal number of clusters, visualize results, and evaluate clustering quality.
## Tools & Libraries
- Python  
- Pandas  
- Matplotlib  
- Scikit-learn 
## Steps Followed
1. **Load and explore dataset**  
2. **Feature selection**: Annual Income & Spending Score  
3. **Standardization**: Scaled features using `StandardScaler`  
4. **Elbow Method**: Found optimal K ≈ 5  
5. **K-Means clustering**: Applied KMeans with K=5  
6. **Visualization**: Scatter plot of clusters with centroids  
7. **Evaluation**: Calculated Silhouette Score  
## Results
- **Optimal clusters (K):** 5  
- **Silhouette Score:** 0.55 (indicates good clustering quality)  
- **Cluster Insights:**  
  - Low income – low spenders  
  - Low income – high spenders  
  - Average income – average spenders  
  - High income – low spenders  
  - High income – high spenders  

##  Conclusion
K-Means successfully segmented customers into **5 meaningful groups** based on income and spending habits. These insights can help businesses in **targeted marketing** and **customer relationship strategies**.
