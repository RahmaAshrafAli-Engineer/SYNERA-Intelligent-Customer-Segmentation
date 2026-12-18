<h1 align="center">SYNERA | Intelligent Customer Segmentation</h1>

<h3 align="center">
  K-Means Clustering for Financial Behavior Analysis
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white">
  <img src="https://img.shields.io/badge/Machine%20Learning-00B4D8?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge">
</p>

<p align="center">
  <strong>Transforming Synthetic Banking Data into Actionable Customer Intelligence.</strong>
</p>


## Project Overview

Customer segmentation is a fundamental capability in data-driven banking, enabling financial institutions to understand different customer behaviors, identify financial patterns, and design more relevant financial products.

This project develops an end-to-end **K-Means Customer Segmentation Pipeline** as part of **SYNERA – Federated Banking Intelligence System**.

Using a synthetic CIB-inspired banking environment, the solution analyzes customer demographics, financial profiles, and transaction behavior to identify four interpretable customer segments.

Beyond clustering, the project evaluates segment stability, examines default-risk patterns without using default labels during model training, and tests whether the segmentation structure generalizes to unseen customers.

> **Data Disclaimer:** All customer, financial, transaction, and loan records used in this project are synthetically generated. CIB is used only as a symbolic bank profile. This project is not affiliated with or endorsed by Commercial International Bank (CIB), and its findings do not represent real bank performance.

## Project Objectives

- Identify meaningful customer groups using unsupervised machine learning.
- Understand financial behavior through income, savings, debt, spending, and transaction activity.
- Develop a reproducible preprocessing and clustering pipeline.
- Evaluate the optimal number of clusters using multiple internal metrics and stability analysis.
- Validate the business relevance of the resulting segments using loan-default information kept outside the clustering inputs.
- Translate customer profiles into actionable banking recommendations.

## Dataset Overview

The analysis uses **40,000 synthetic customer records** from Bank 1.

The workflow integrates customer information, financial profiles, and aggregated transaction activity.

| Data Source | Purpose |
|---|---|
| `customers.csv` | Customer demographics and profile information |
| `financial_profiles.csv` | Income, expenses, savings, and debt indicators |
| `transactions.csv` | Transaction activity aggregated at customer level |
| `loan_applications.csv` | Default information used for validation only |

Large transaction data is processed in chunks to reduce memory consumption.

Data quality checks cover missing values, duplicate records, customer ID uniqueness, and consistency across the integrated tables.

## Methodology

### 1. Data Integration & Feature Engineering

The raw datasets are joined using `customer_id`.

Transaction-level records are aggregated into customer-level behavioral indicators, including:

- Total transaction count
- Average transaction amount
- Total credit amount
- Total debit amount

Financial ratios are used to represent customer affordability and spending behavior.

### 2. Exploratory Data Analysis

The analysis examines:

- Customer demographics and financial distributions
- Income, savings, and debt patterns
- Transaction activity
- Feature correlations
- Skewness and potential outliers

Outliers are retained because extreme financial values may represent legitimate customer profiles rather than data errors.

### 3. Feature Selection

Six features are selected to represent complementary customer dimensions:

| Feature | Business Dimension |
|---|---|
| `age` | Customer life stage |
| `monthly_income` | Earning power |
| `savings` | Financial wealth buffer |
| `debt_to_income_ratio` | Financial leverage |
| `Total_Transactions` | Banking engagement |
| `expense_to_income_ratio` | Spending pressure |

Redundant variables are excluded to reduce repeated representation of similar financial information in the distance-based clustering process.

### 4. Data Preprocessing

A structured preprocessing pipeline is applied:

- `log1p` transformation for monthly income and debt-to-income ratio.
- Yeo-Johnson transformation for savings, preserving zero values.
- `StandardScaler` to normalize feature scales.

The complete transformation sequence is incorporated into a reusable Scikit-learn pipeline.

### 5. Selecting the Number of Clusters

Candidate values of K from 2 to 10 are evaluated using:

- Elbow / Inertia
- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Index
- Adjusted Rand Index (ARI) stability analysis

**Final selection: K = 4**

K = 2 achieved a higher Silhouette Score, but produced overly broad groups for the intended banking use case. K = 4 was selected based on stability, cluster-size balance, and business interpretability.

### 6. Final K-Means Model

The final model combines preprocessing and K-Means in a single Scikit-learn Pipeline.

The resulting customer profiles are named using cluster-level financial and behavioral characteristics rather than relying on arbitrary cluster IDs.

## Customer Segments

The model identifies four customer profiles:

| Customer Segment | Share | Key Characteristics |
|---|---:|---|
| High-Income Savers | 31.66% | Highest income and savings, with relatively low debt-to-income levels |
| Low-Income Customers | 30.18% | Lowest average income and savings, with a comparatively limited financial buffer |
| Active Transaction Customers | 20.70% | Highest transaction activity, averaging approximately 74 transactions |
| High Debt-Burdened Customers | 17.46% | Highest debt-to-income and expense ratios, with debt present for nearly all customers |

### Business Interpretation

Each segment represents a different customer need:

- **High-Income Savers:** Premium savings and investment opportunities.
- **Low-Income Customers:** Savings-building products and accessible financial solutions.
- **Active Transaction Customers:** Engagement-based rewards and transaction-linked offers.
- **High Debt-Burdened Customers:** Affordability assessment, debt-management support, and closer risk monitoring.

These are suggested business actions derived from synthetic customer profiles, not validated policies for real financial institutions.

## Model Evaluation & Validation

### Clustering Evaluation

| Metric | Result |
|---|---:|
| Selected K | 4 |
| Silhouette Score | 0.144 |
| Davies-Bouldin Index | 1.78 |
| Calinski-Harabasz Index | 6,466 |
| Stability (ARI) | Approximately 0.96 |

The relatively low Silhouette Score indicates overlapping customer profiles rather than sharply separated natural clusters.

The four-cluster solution was retained because it offered a stable, balanced, and interpretable segmentation structure.

### Business Validation: Default Risk by Segment

The default label was excluded from the clustering features and used only after segmentation to examine the relationship between customer profiles and observed default patterns.

| Customer Segment | Default Rate |
|---|---:|
| High-Income Savers | 5.44% |
| Active Transaction Customers | 9.04% |
| Low-Income Customers | 10.93% |
| High Debt-Burdened Customers | 19.84% |

The results show different default-rate patterns across the four segments in this synthetic dataset.

**Important:** This is descriptive business validation, not proof of causality or real-world credit-risk performance. The synthetic data generator itself may contribute to the observed relationship.

### Generalization Test

A local 80/20 hold-out experiment was performed using Bank 1's training customers.

The pipeline was fitted on the development subset and evaluated on unseen hold-out customers. Segment proportions and the ordering of default rates remained broadly consistent.

The reserved `global_test` dataset was deliberately not used in this notebook, preserving it for the separate federated evaluation stage.

## Model Deployment Artifacts

The complete preprocessing and clustering pipeline is saved as a reusable artifact.

| Artifact | Description |
|---|---|
| `segmentation_pipeline.pkl` | Fitted preprocessing and K-Means pipeline |
| `segment_names.json` | Mapping between cluster IDs and business segment names |
| `customer_segmentation_results.csv` | Customer-level segmentation results |
| `segment_recommendations.csv` | Segment risk profiles and suggested business actions |

### Using the Saved Pipeline

```python
import json
import joblib
import pandas as pd

pipeline = joblib.load("outputs/segmentation_pipeline.pkl")

with open("outputs/segment_names.json", "r") as file:
    segment_names = {
        int(key): value
        for key, value in json.load(file).items()
    }

FEATURES = [
    "age",
    "monthly_income",
    "savings",
    "debt_to_income_ratio",
    "Total_Transactions",
    "expense_to_income_ratio"
]

customer_data["Segment"] = (
    pd.Series(
        pipeline.predict(customer_data[FEATURES]),
        index=customer_data.index
    ).map(segment_names)
)
```

## Technologies & Tools

- Python
- Pandas & NumPy
- Scikit-learn
- K-Means Clustering
- PCA
- SciPy
- Matplotlib & Seaborn
- Joblib
- Jupyter Notebook

## Project Structure

```text
SYNERA-Intelligent-Customer-Segmentation/
│
├── customer_segmentation_Model_v2.ipynb
│
├── bank_1/
│   └── train/
│       ├── customers.csv
│       ├── financial_profiles.csv
│       ├── transactions.csv
│       ├── loan_applications.csv
│       ├── loan_history.csv
│       └── repayments.csv
│
├── outputs/
│   ├── segmentation_pipeline.pkl
│   ├── segment_names.json
│   ├── customer_segmentation_results.csv
│   └── segment_recommendations.csv
│
├── requirements.txt
└── README.md
```

## Installation & Execution

1. Clone the repository:

```bash
git clone https://github.com/RahmaAshrafAli-Engineer/SYNERA-Intelligent-Customer-Segmentation.git
```

2. Navigate to the project directory:

```bash
cd SYNERA-Intelligent-Customer-Segmentation
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Configure the dataset path in the notebook to point to the `bank_1/train` directory.

5. Open and execute the notebook:

```bash
jupyter notebook customer_segmentation_Model_v2.ipynb
```

**Reproducibility note:** The saved pipeline was serialized using Scikit-learn 1.9.1. Use the compatible version specified in `requirements.txt` when loading the existing `.pkl` artifact.

## Limitations & Future Work

- The Silhouette Score indicates overlapping customer groups.
- All findings are based on synthetic data.
- The current model is trained on Bank 1 only.
- Cross-bank generalization has not yet been established.
- Federated K-Means integration remains a separate development stage.

Future directions include cross-bank segmentation analysis, Federated K-Means, and integration of customer segments into SYNERA's loan recommendation and risk intelligence components.

## Author

**Rahma Ashraf Ali Faragallah**

**Team Leader | AI Lead & AI Developer**

Part of **SYNERA – Federated Banking Intelligence System**.

- GitHub: [RahmaAshrafAli-Engineer](https://github.com/RahmaAshrafAli-Engineer)
- LinkedIn: [Rahma Faragallah](https://linkedin.com/in/rahma-faragallah-22b132321)

---

*Built as part of an applied AI and Machine Learning graduation project.*
