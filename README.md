# 🎯 Customer Intelligence & Retention System: A Multi-Phase ML Approach

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Scikit-Learn](https://img.shields.io/badge/Model-Random%20Forest-orange.svg)](https://scikit-learn.org/)
[![Power BI](https://img.shields.io/badge/Dashboard-Power%20BI-yellow.svg)](https://powerbi.microsoft.com/)

## 📌 1. Project Overview & Business Problem
In the highly competitive retail sector, acquiring a new customer is **5x more expensive** than retaining an existing one. This project implements a comprehensive **Customer Intelligence System** that enables businesses to proactively manage customer churn and optimize marketing spend.

By utilizing a year's worth of transactional data from an online retail store, we developed an end-to-end pipeline that transforms raw data into actionable business intelligence using **RFM Analysis, Unsupervised Clustering (K-Means), and Supervised Classification (Random Forest)**.

---

## 📊 2. Strategic Dashboard (Power BI)
Our Strategic Dashboard serves as the "Command Center" for decision-makers, providing a high-level view of the business pulse.

![Customer Intelligence Dashboard](images/dashboard.png)

### 🗝️ Strategic KPIs Explained
- **Churn Rate (46.40%)**: Calculated based on a 200-day inactivity threshold. This high figure indicates a critical need for re-engagement strategies.
- **Total Revenue (₹ 737.33K)**: The primary top-line metric, aggregated across all customer interactions.
- **Avg Revenue per Customer (737.33)**: Benchmarking the baseline value of our user base.

### 📈 Visual Insights
- **Revenue Contribution**: Identifies which segments are the primary "Top Line" drivers.
- **Customer behavior (Recency vs Monetary)**: A quadrant-style view showing how 'At Risk' customers differ from 'Champions' in their spending patterns.
- **Churn Distribution**: Highlights that the 'Lost' segment contains 100% of churned users, while 'Champions' maintain the highest retention.

---

## 🛠️ 3. Technical Blueprint: The ML Pipeline

### 🔄 Phase 1: Data Engineering & RFM Calculation
We engineered three critical features to capture the "essence" of customer behavior:
- **Recency (R)**: Period since the last transaction. Lower values = Higher engagement.
- **Frequency (F)**: Total number of transactions. Higher values = Brand loyalty.
- **Monetary (M)**: Total transaction value. Primary driver for revenue growth.

### 🤖 Phase 2: Unsupervised Learning (K-Means Clustering)
We utilized **K-Means Clustering** to discover hidden patterns within our RFM tiers.
- **Optimization**: The **Elbow Method** (shown below) was used to find the optimal 'K' clusters by analyzing the within-cluster sum of squares (Inertia).
![Elbow Method](images/elbow_method.png)

### 🎯 Phase 3: Supervised Learning (Churn Prediction)
A **Random Forest Classifier** was trained to predict whether a customer is likely to churn in the next cycle.
- **Insights**: The model identified **Recency** as the #1 predictor of churn, followed by Monetary value.
![Feature Importance](images/feature_importance.png)

---

## 📊 4. Results & Segment Breakdown
| Segment | Profile | Strategy |
| :--- | :--- | :--- |
| **Champions** | High Spend, High Frequency, Recent | Reward & Upsell |
| **At Risk** | Valuable but haven't purchased recently | Immediate Retention Offers |
| **Regular** | Moderate activity and spend | Nurture & Migration |
| **Lost** | Long-term inactive | Low-cost Win-back or Sunset |

![Customer Segments](images/customer_segments.png)

---

## 🏗️ 5. Tech Stack
| Component | Technology |
| :--- | :--- |
| **Data Orchestration** | Python (Pandas, NumPy) |
| **Machine Learning** | Scikit-learn |
| **Visualization (Dev)** | Matplotlib, Seaborn |
| **Business BI** | Microsoft Power BI |

---

## 📁 6. Project Structure
```text
Customer Intelligence & Retention System/
│
├── data/                       # Raw and processed CSV data
│   ├── online_retail_data.csv
│   └── customer_intelligence.csv
│
├── notebooks/                  # Analytical Jupyter Notebooks
│   └── customer_intelligence_analysis.ipynb
│
├── src/                        # Source implementation scripts
│   └── extract_plots.py
│
├── images/                     # Visual assets & dashboard exports
│   ├── dashboard.png
│   ├── elbow_method.png
│   ├── feature_importance.png
│   └── customer_segments.png
│
├── requirements.txt            # Dependency configuration
└── README.md                   # Technical documentation
```

---

## 👤 7. Contact
**Prasang Jain**  
📧 [mejainprasang43@gmail.com](mailto:mejainprasang43@gmail.com)

---
*Developed as part of the Customer Intelligence & Retention Professional Portfolio.*
