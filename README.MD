# Customer Segmentation Analysis

![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)
![Machine Learning](https://img.shields.io/badge/focus-Machine%20Learning-orange)
![License](https://img.shields.io/badge/license-MIT-green)

An end-to-end data science project focused on segmenting a business's customer base into distinct groups based on purchasing behavior, demographics, and engagement metrics. This analysis enables targeted marketing strategies, optimized product offerings, and improved customer retention.

---

## 📌 Project Overview
Understanding customer behavior is critical for business growth. This project applies unsupervised machine learning techniques (Clustering) to group customers with similar characteristics. 

By identifying these distinct personas, marketing and product teams can transition from a "one-size-fits-all" approach to highly personalized data-driven campaigns.

## 🛠️ Tech Stack & Libraries
* **Language:** Python
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Machine Learning:** `scikit-learn` (K-Means, Agglomerative Clustering, PCA)
* **Environment:** Jupyter Notebook / VS Code

---

## 📊 Dataset Description
The dataset used contains historical customer transaction and demographic records. Key features include:
* `CustomerID`: Unique identifier for each customer.
* `Age` / `Gender`: Basic demographic information.
* `Annual Income`: Annual income of the customer.
* `Spending Score`: A score assigned by the business based on customer behavior and purchasing history.
* `Recency, Frequency, Monetary (RFM)` *(if applicable)*: Days since last purchase, total number of purchases, and total spend.

---

## 🚀 Workflow & Methodology

### 1. Data Cleaning & Preprocessing
* Handled missing values and removed duplicate records.
* Outlier detection and treatment using the Interquartile Range (IQR) method.
* Feature encoding for categorical variables and feature scaling via `StandardScaler`.

### 2. Exploratory Data Analysis (EDA)
* Analyzed distributions of income, age, and spending behavior.
* Identified correlations between demographic traits and purchasing power.

### 3. Clustering & Model Building
* Used the **Elbow Method** and **Silhouette Analysis** to determine the optimal number of clusters ($K$).
* Implemented **K-Means Clustering** as the primary segmentation algorithm.
* Applied **Principal Component Analysis (PCA)** to reduce dimensionality for cluster visualization.

### 4. Cluster Interpretation (Example Outputs)
* **Cluster 0 (Frugal Shoppers):** High income, low spending.
* **Cluster 1 (Target Market):** High income, high spending.
* **Cluster 2 (Budget Conscious):** Low income, high spending.
* **Cluster 3 (Conservative):** Low income, low spending.

---

## 📈 Key Insights & Business Recommendations
* **High-Income/High-Spend (Champions):** Launch exclusive loyalty rewards and early access to new premium products.
* **Low-Income/High-Spend (Value Seekers):** Target with flash sales, discount bundles, and promotional offers.
* **High-Income/Low-Spend (Untapped Potential):** Send personalized newsletters highlighting product quality and reviews to build trust.

---

## 🏃‍♂️ How to Run This Project

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/dineshdabbera/customer-segmentation-analysis.git](https://github.com/dineshdabbera/customer-segmentation-analysis.git)
   cd customer-segmentation-analysis
