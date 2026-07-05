# Customer Segmentation (Minor Project 2)

## Problem Statement
The objective of this project is to perform customer segmentation for a retail mall. By analyzing customer data such as age, annual income, and spending scores, we aim to identify distinct groups (clusters) of customers. This addresses a real-world business need to understand customer behavior and enable targeted marketing strategies.

## Dataset
* **Source:** [Kaggle - Mall Customer Segmentation Data](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
* **Description:** The dataset contains demographic information of 200 customers, including Gender, Age, Annual Income (k$), and a Spending Score (1-100). The dataset is stored in the `data/` directory.

## Methodology
1. **Data Preprocessing:** Dropped the `CustomerID` column, performed label encoding on the `Gender` feature, and applied `StandardScaler` to normalize the data, ensuring the distance-based clustering model operates correctly.
2. **Exploratory Data Analysis (EDA):** Analyzed feature distributions and correlations to understand relationships between income and spending habits (available in the `results/` directory).
3. **Model Development:** Trained a **K-Means Clustering** algorithm. The optimal number of clusters (k=5) was determined using the Elbow Method.
4. **Evaluation:** Evaluated the model using the **Silhouette Score** to measure the density and separation of the generated clusters.

## Results
The K-Means model successfully partitioned the customers into five meaningful segments.
* **Optimal Clusters (k):** 5
* **Silhouette Score:** [Insert your score here, e.g., 0.55]

![Elbow Method](results/elbow_method.png)
* **Elbow Plot:** Visualized the reduction in WCSS to justify the choice of k=5.

![Customer Segments](results/customer_segments.png)
* **Cluster Visualization:** The scatter plot illustrates customer segments based on "Annual Income" versus "Spending Score," clearly highlighting distinct behavioral groups.

## Conclusion
The K-Means clustering approach successfully identified five distinct customer personas, ranging from "High-Income/High-Spending" (Target Customers) to "Low-Income/Low-Spending" (Cautious Customers). These insights provide actionable intelligence for personalized marketing initiatives.

